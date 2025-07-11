# :information_source: Usage

hera_subscribe allows for the creation of a sort of publisher/subscriber link between processes or between Hera and processes. To note that Hera uses hera_subscribe for certain triggers, that can or cannot be useful for your upper level application.
 
# :hammer: API

## hera_subscribe:subscribe(Pid):
Used to add a process to the subscribers. `Pid` is the Pid of the process.

## hera_subscribe:notify(Msg):
Sends a message to all subscribers. Msg can be anything you want. The message will be of form `{hera_notify, Msg}`

| [:arrow_backward: Previous Page](https://github.com/Nicodaube/hera/wiki/Hera-Com) | [:house:](https://github.com/Nicodaube/hera/wiki/Home) | [:arrow_forward: Next Page](https://github.com/Nicodaube/hera/wiki/Hera-Matrix)
| --- | --- | ---