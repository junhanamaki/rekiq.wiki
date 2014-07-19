### Installation

Add this line to your application's Gemfile:

    gem 'rekiq'

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install rekiq

### Usage

1. Require rekiq after sidekiq, since rekiq won't require sidekiq by itself:

        require 'sidekiq'
        require 'rekiq'

    If rekiq is required and module Sidekiq is not defined it will raise an error of type Rekiq::SidekiqNotLoaded. Sidekiq needs to be loaded so that rekiq can extend Sidekiq::Worker and add custom middlewares.

2. Define a sidekiq worker as normal:

        class ExampleWorker
          include Sidekiq::Worker

          def perform(arg1, arg2)
          end
        end

3. Create a schedule object with the recurrence rules of your choice, for now let's keep it simple and use [ice_cube](https://github.com/seejohnrun/ice_cube) as our schedule (more about schedule object at [The schedule object](https://github.com/junhanamaki/rekiq/wiki/The-schedule-object)):

        require 'ice_cube'

        # create schedule for worker to repeat every friday at 2am
        schedule = IceCube::Schedule.new do |s|
            s.rrule IceCube::Rule.daily.day(:friday).hour_of_day(2)
          end

4. Requiring rekiq adds method 'perform_recurringly' to your worker, which receives the schedule object as first argument, followed by worker arguments:

        # start your worker
        ExampleWorker.perform_recurringly(schedule, 'argument_1', 'argument_2')