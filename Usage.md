Start server:

    tomee-cli.core=> (start "[path-to-tomee]")    // Without TOMEE_HOME variable defined.
    tomee-cli.core=> (start)                      // With TOMEE_HOME variable defined.

Stop server:

    tomee-cli.core=> (stop "[path-to-tomee]")     // Without TOMEE_HOME variable defined.
    tomee-cli.core=> (stop)                       // With TOMEE_HOME variable defined.

Restart server:

    tomee-cli.core=> (restart "[path-to-tomee]")  // Without TOMEE_HOME variable defined.
    tomee-cli.core=> (restart)                    // With TOMEE_HOME variable defined.

Print versions of the environment:

    tomee-cli.core=> (version "[path-to-tomee]")  // Without TOMEE_HOME variable defined.
    tomee-cli.core=> (version)                    // With TOMEE_HOME variable defined.

Deploy application:

    tomee-cli.core=> (deploy "[path-to-tomee]" "[path-to-war/ear-file]")
    tomee-cli.core=> (deploy "[path-to-war/ear-file]")

Undeploy application:

    tomee-cli.core=> (undeploy "[path-to-tomee]" "[war/ear-file]")
    tomee-cli.core=> (undeploy "[war/ear-file]")