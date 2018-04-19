## Opening an Erlang shell for running a unit or integration test

Rebar lets you open an Erlang shell in a certain environment, in this case test. With `--apps` you provide the list of applications that should be started. The `""` specifies the empty list.

```unix
rebar3 as test shell --apps ""
```
or for system testing
```unix
rebar3 as system_test shell --apps ""
```

Starting 
```erlang
    application:load(aecore),
    TempDir = aec_test_utils:create_temp_key_dir(),
    application:set_env(aecore, keys_dir, TempDir),
    application:set_env(aecore, password, <<"secret">>),
    application:ensure_all_started(aecore).
```

Now you can play around with your application. After which you can clean up the temporary directory that you created.

```erlang
 aec_test_utils:remove_temp_key_dir(TempDir).
```