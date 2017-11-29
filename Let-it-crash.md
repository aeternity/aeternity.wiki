# Let it crash

In Erlang there is a philosophy to not program defensively if you are actually not really knowing how to handle the error message. For example, your process needs a public key to work at all. You read your public key from disk, but the disk fails. The solution might be to restart the process on a different node with a working disk. But it is not the process itself to decide that, the logic for this will be elsewhere. In such a situation, you log the failure and exit the process.

## Aec core

### Process tree

Below we present the process tree and the restart logic. This logic determines partly how some errors are handled.
[[images/AeCoreProcessTree.jpg]]

### Events that result in exit

* Application top node: aecore_app may crash on startup when lager not present or lager:info/1 returning an error message.     In other words, **if we cannot log, we cannot start the core application**.
```erlang
start(_StartType, _StartArgs) ->
    ok = lager:info("Starting aecore node"),
    aecore_sup:start_link().
```
In fact, starting the application depends on a whole bunch of other applications that need to be started before. These dependencies are specified in [aecore.app.src](../tree/master/apps/aecore/src/aecore.app.src) and tested by [aecore_tests.erl](../tree/master/apps/aecore/test/aecore_tests.erl).

* Key server: aec_keys may crash at startup if incorrectly configured; precisely if no password is provided. This seems reasonable behaviour, since we cannot mine if the keys cannot be found. On the other hand, one might want to start a core that only receives blocks and then no key is needed.

```erlang
        case aeu_env:user_config([<<"keys">>, <<"password">>]) of
            undefined ->
                {ok, P} = application:get_env(aecore, password),
                P;
            {ok, P} ->
                P
        end
```

