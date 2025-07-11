# Adding the Hera dependency
Hera has been developed to work in the GRiSP board. Here you will find how to link hera inside your GRiSP project. For how to start a GRiSP project, refer to the :fish: [GRiSP Wiki](https://github.com/grisp/grisp/wiki/Creating-Your-First-GRiSP-Application). 

First, insert the hera and hera_synchronization dependencies inside your `rebar3.config` file. Your rebar.config File should look like this.
```erlang
{deps, [
    {grisp, {git, "https://github.com/grisp/grisp", {branch, "master"}}},
    {epmd, {git, "https://github.com/erlang/epmd", {ref, "4d1a59"}}},
    {hera, {git , "https://github.com/Nicodaube/hera" , {branch , "main"}}},
    {hera_synchronization, {git, "https://github.com/sebkm/hera_synchronization", {branch, "master"}}}
]}.
```

Then use the `rebar3 grisp build` command to build your project. You should see that it downloads all the dependencies inside your project. In case you modify something to a customized hera version, don't forget to upgrade the framework with each commit : `rebar3 upgrade hera`

# Start Hera at boot time

To ensure that Hera is started at boot time, giving you access to all its functionalities, add Hera to the `applications` field of the PROJECT.app.src file :

```erlang
{applications, [
        kernel,
        stdlib,
        grisp,
        hera
    ]},

```

# Setting Hera in debug mode
To see all the internal workings of Hera, add the following field to the `${PROJECT}/config/sys.config` file :

```
    {hera, [
        {startup_args, [true]}
    ]}
```

| :heavy_equals_sign: | [:house:](https://github.com/Nicodaube/hera/wiki/Home) | [:arrow_forward: Next Page](https://github.com/Nicodaube/hera/wiki/Hera-Measure)
| --- | --- | ---
