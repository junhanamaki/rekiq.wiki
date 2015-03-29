Rekiq can be configured for each work or globally. Configuration attributes with the same name will default to the values in global configuration if there's no individual configuration. Also note that some options are specific to each configuration level (more on that later).

To configure rekiq globally do:

    Rekiq.configure do |config|
      config.schedule_post_work  = false
      config.work_time_shift     = 0
      config.work_time_tolerance = 15 * 60
      config.schedule_expired    = false
    end

To set configuration for individual work do as following:

    ExampleWorker.perform_recurringly(schedule) do |config|
      config.schedule_post_work  = false
      config.work_time_shift     = 0
      config.work_time_tolerance = 15 * 60
      config.schedule_expired    = false
      config.addon               = 'some value'
      config.starting_at         = Time.now

      config.rekiq_cancel_args('argument_1', 'argument_2')
    end

What each option does:

schedule_post_work (default false, available globally and individually):
* Indicates if next work is to be scheduled after or before the work is completed. This is important when we want to guarantee that next work doesn't run before current one terminates.

work_time_shift (default 0, available globally and individually):
* The work_time (the time the worker is scheduled to do its job) is the value returned by method next_occurrence from schedule object. To this returned value we may want to apply a shift, so that the job happens sooner or later. This is done by setting the value in work_time_shift.

        # simplified example of work_time calculation with work_time_shift
        work_time = schedule.next_occurrence(previous_work_time) + work_time_shift

work_time_tolerance (default 0, available globally and individually):
* Value must be 0 or positive. This is used to calculate if a work time is expired or not, and if it's expired it won't be used to schedule next work, meaning it will calculate the next work time until a non expired is found. An expired work time is given by:

        work_time < Time.now - work_time_tolerance

schedule_expired (default false, available globally and individually):
* Indicates if expired works are to be scheduled or not.

addon:
* Can be used to store any primitive object (String, Hash, Array, ...) to be used by [sidekiq middlewares](https://github.com/mperham/sidekiq/wiki/Middleware). The value is stored in msg['rq:ctr']['ao']:

        def call(worker, msg, queue)
          # get value
          addon = msg['rq:addon']
        end

* This can be useful when we want to control recurring workers (practical example at [Terminating workers](https://github.com/junhanamaki/rekiq/wiki/Terminating-workers)).

starting_at:
* Indicates the time from which we want to start to calculate work times. It's important to note that if you want to start scheduling from the past you must also set option schedule_expired to true.