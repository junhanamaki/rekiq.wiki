What we call a schedule object is simply an object that is responsible for calculating the times at which the worker should run. Initially rekiq depended on [ice_cube](https://github.com/seejohnrun/ice_cube), but that dependency ended up being removed because what we need is just an object that has the following behavior:

  * object must responds to method next_occurrence, receives one argument of type Time, and returns a Time with the value of next work time

  * object must be serializable with YAML::dump, and deserializable with YAML::load

What this means in code:

    # returns next occurrence time calculated from Time.now
    next_occurrence = schedule.next_occurrence(Time.now)

    # serializable with YAML::dump
    dump = YAML::dump(schedule)

    # deserializable with YAML::load
    schedule = YAML::load(dump)