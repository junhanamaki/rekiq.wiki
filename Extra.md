We already said that after requiring rekiq, a Sidekiq::Worker will gain the method 'perform_recurringly'. Besides that the worker instance also gains a new method:

scheduled_work_time:
* returns the time at which the worker is scheduled to run.

        class ExampleWorker
          include Sidekiq::Worker

          def perform
            logger.info "worker scheduled to run at #{scheduled_work_time} " \
                        "and is running at #{Time.now}"
          end
        end