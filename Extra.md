We already said that after requiring rekiq, a Sidekiq::Worker will gain the method 'perform_recurringly'. Besides that the worker instance also gains the following attributes:

scheduled_work_time:
* indicates the work time for current work:

        class ExampleWorker
          include Sidekiq::Worker

          def perform
            logger.info "worker scheduled to run at #{scheduled_work_time} " \
                        "and is running at #{Time.now}"
          end
        end

estimated_next_work_time:
* indicates the estimated work time for the next work (estimated because it depends on the configuration, if it's configured to schedule post work than next work time could depend on the time at which the current work terminated):

        class ExampleWorker
          include Sidekiq::Worker

          def perform
            logger.info "next work is scheduled to run at #{estimated_next_work_time}"
          end
        end