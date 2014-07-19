By default, a recurring worker will keep repeating its work until schedule.next_occurrence returns nil. Besides that the only way to stop a worker is to remove the job from redis (a functionality that rekiq does not provide), or you could control your worker using your own [sidekiq middleware](https://github.com/mperham/sidekiq/wiki/Middleware).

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