By default, a recurring worker will keep repeating its work until schedule.next_occurrence returns nil. Rekiq provides two ways to cancel workers:
  * by canceller method: create a canceller method in worker and set it up under sidekiq_options
  * by middleware: set up a [sidekiq middleware](https://github.com/mperham/sidekiq/wiki/Middleware) to cancel yield

### by canceller method

If the hash passed to sidekiq_options contains a key called 'recurrence_canceller_name' with the name of the canceller method as value, that method will be invoked before scheduling next work. This method has to return a boolean, so that:

  * when true the worker will be cancelled
  * when false the worker will be executed

Keep in mind that since this runs before worker's perform method you will be canceling that work also.

1. create and set up your canceller method in worker:

        class ExampleWorker
          include Sidekiq::Worker

          sidekiq_options recurrence_canceller_name: :cancel

          def cancel(work_id)
            # for this example imagine that we have a db which stores information
            # about scheduled works, and for convenience it has a method that
            # returns true or false when asked if active
            work = Work.find(work_id)
            !work.active?
          end
        end

2. schedule your worker by passing work_id in config:

        Worker.perform_recurringly do |config|
          config.recurrence_canceller_args(work_id)
        end

### by middleware

Assuming that you know how the middleware works it's quite simple, so let's build an example middleware that will control if a worker should be canceled or not, by using msg addon to store a tag for worker.

1. create middleware

        class ExampleMiddleware
          # we'll be building a server middleware, so must answer to call
          # and receive three arguments
          def call(worker, msg, queue)
            # get value stored in addon
            tag = msg['rq:addon']

            # Tag validator verifies if workers with this tag are still active 
            # by connecting to a data base, for example
            tag_validator = TagValidator.new(tag)

            # if tag is still we yield so that worker proceeds
            # if not just don't yield and worker will be canceled
            yield if tag.active?
          end
        end

2. add created middleware right after sidekiq middlewares, so that it runs before rekiq middlewares, otherwise it would run after the worker is rescheduled:

        Sidekiq.configure_server do |config|
          config.server_middleware do |chain|
            # this is just to ensure that we add our ExampleMiddleware after the last
            # sidekiq middleware, and varies depending on ActiveRecord being loaded or not
            if defined?(Sidekiq::Middleware::Server::ActiveRecord) and
               chain.exits?(Sidekiq::Middleware::Server::ActiveRecord)
              chain.insert_after Sidekiq::Middleware::Server::ActiveRecord,
                                 ExampleMiddleware
            else
              chain.insert_after Sidekiq::Middleware::Server::RetryJobs,
                                 ExampleMiddleware
            end
          end
        end

3. Now just schedule your recurring worker, by passing the tag:

        ExampleWorker.perform_recurringly(schedule, 'argument_1', 'argument_2') do |config|
          config.addon = 'worker_tag_1'
        end

Now when sidekiq grabs our worker to run it will first make a call to our ExampleMiddleware, and there we verify if worker with 'worker_tag_1' is still active, if active we yield, and if not we do nothing and the worker will be terminated.