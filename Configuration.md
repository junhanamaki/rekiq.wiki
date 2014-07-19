Rekiq can be configured for each work or globally. Configuration attributes with the same name will default to the values in global configuration if there's no configuration at job level.

To configure rekiq globally just do:

    Rekiq.configure do |config|
      config.shift = 0
      config.schedule_post_work = false
      config.expiration_margin  = 15 * 60
      config.schedule_expired   = false
    end

To configure work individually you do it when invoking perform_recurringly:

    ExampleWorker.perform_recurringly(schedule) do |config|
      config.shift = -5 * 60
      config.addon = 'some_id'
      config.schedule_post_work = false
      config.expiration_margin  = 15 * 60
      config.schedule_expired   = false
    end

What each option does:

schedule_post_work (default false):
* indicates if next work is to be scheduled after or before the work is completed. This is important when we want to guarantee that next work doesn't run before current one terminates.

expiration_margin (default 0):
* value must be 0 or positive. This is used to calculate if a work time is expired or not. An expired work time is given by:

        work_time < Time.now - expiration_margin

schedule_expired (default false):
* indicates if expired works are to be scheduled or not.

shift (default 0):
* indicates the shift we want to apply to next_occurrence to obtain our work time. This means that work time will be given by:

        # simplified example of work_time calculation with shift
        work_time = schedule.next_occurrence(previous_work_time) + shift

addon:
* can be used to store any primitive object (String, Hash, Array, ...) to be used by [sidekiq middlewares](https://github.com/mperham/sidekiq/wiki/Middleware). The value is stored in msg['rq:addon']:

        def call(worker, msg, queue)
          # get value
          addon = msg['rq:addon']
        end

This can be useful when we want to control recurring workers (practical example at [Terminating workers](https://github.com/junhanamaki/rekiq/wiki/Terminating-workers)).