# :information_source: Usage

Hera measure is one of the most important modules in the hera framework. It defines the behaviour (check informations on [erlang behaviors](https://www.erlang.org/doc/system/design_principles.html)) that you can use inside your application to gather data from any source. To use it add the two following lines at the top of your module : 
```
-behavior(hera_measure).
-export([init/1, measure/1]).
```

# :hammer: API/Function to implement

# `init(Args)`:

This function will be called once when the module implementing the hera_measure behavior is spawned. It is here that you can do all the calibration and initial configuration of your process. To finish the initialization phase of your process, you will need to return something of the form : `{ok, INITIAL_STATE, HERA_INTERNAL_STATE}` where : 
* **INITIAL_STATE** contains the initial state available afterwards in the measure function. It is usually formed as a map. If you want to store your data on the same device, it is usually good to at least set an internal sequence number in that state (see later why).
* **HERA_INTERNAL_STATE** contains the important information to start the periodic measure stage. It is a map where you can set various fields : 
    1) `name` for the hera_measure instance (**required**).
    2) `sync` (TODO, what does it do ?).
    3) `monitor` that defines a monitoring process. (TODO, how to define it ?)
    4) `timeout` that defines the time between two successive measure calls (**required**)
    5) `seq` for the initial measure sequence number.
    6) `iter` for the maximum number of iteration (can be set to the atom : infinity).

# `measure(State)`:

Here lies the heart of the hera_measure behavior. You can here implement your measure logic. To end a measure function you can either return : 
* `{undefined, NEW_INTERNAL_STATE}` when you want to discard your measure.
* `{ok, Vals, NEW_INTERNAL_STATE}` when you accept your measure, this will send a `{hera_data, NAME, NODE, SEQ, Vals}` message to all known devices with the name and seq coming from the hera internal state and the node being the current node identificator.
* `{ok, Vals, NAME, FROM, NEW_INTERNAL_STATE} also when you accept your measure, this will allow you to have a more personalized message though. It will send a message of type `{hera_data, NAME, FROM, SEQ, Vals}`.
* {no_share, NEW_INTERNAL_STATE} same as undefined but act as a real hera measure iteration.
* `{stop, Reason}` when an error occurred and you want this hera_measure process to die. 

If you also want to save your measure in the current hera instance, you can do so by adding a `hera_data:store(NAME, FROM, SEQ, Vals)` line before returning. It is not done in the behavior to allow more flexibility, since the store can sometime take a bit of time.

# Spawning a hera_measure module

To start a hera_measure module, simply use `hera:start_measure(MODULE_NAME, ARGS)`.

| [:arrow_backward: Previous Page](https://github.com/Nicodaube/hera/wiki/Adding-Hera-to-a-GRiSP-project) | [:house:](https://github.com/Nicodaube/hera/wiki/Home) | [:arrow_forward: Next Page](https://github.com/Nicodaube/hera/wiki/Hera-Data)
| --- | --- | ---