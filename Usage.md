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

Add new mail resource in tomee.xml:

    tomee-cli.core=> (add-new-mail-resource ["[id-to-resource]" "[host-to-email-server]" "[port-to-email-server]" "[protocol-to-email-server]" "[is-auth [true/false]" "[username]" "[password]"])
    tomee-cli.core=> (add-new-mail-resource ["[path-to-tomee]" "[id-to-resource]" "[host-to-email-server]" "[port-to-email-server]" "[protocol-to-email-server]" "[is-auth [true/false]" "[username]" "[password]"])

Add new datasource in tomee.xml:

      tomee-cli.core=> (add-new-datasource-resource ["[id-to-resource]" "[jdbc-drive]" "[jdbc-url]" "[username]" "[password]" "[jtamanaged]"])
      tomee-cli.core=> (add-new-datasource-resource ["[path-to-tome]" "[id-to-resource]" "[jdbc-drive]" "[jdbc-url]" "[username]" "[password]" "[jtamanaged]"])