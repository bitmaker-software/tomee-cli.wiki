### Start server:

    tomee-cli.core=> (start "[path-to-tomee]")    // Without TOMEE_HOME variable defined.
    tomee-cli.core=> (start)                      // With TOMEE_HOME variable defined.

### Stop server:

    tomee-cli.core=> (stop "[path-to-tomee]")     // Without TOMEE_HOME variable defined.
    tomee-cli.core=> (stop)                       // With TOMEE_HOME variable defined.

### Restart server:

    tomee-cli.core=> (restart "[path-to-tomee]")  // Without TOMEE_HOME variable defined.
    tomee-cli.core=> (restart)                    // With TOMEE_HOME variable defined.

### Print versions of the environment:

    tomee-cli.core=> (version "[path-to-tomee]")  // Without TOMEE_HOME variable defined.
    tomee-cli.core=> (version)                    // With TOMEE_HOME variable defined.

### Deploy application:

    tomee-cli.core=> (deploy "[path-to-tomee]" "[path-to-war/ear-file]")
    tomee-cli.core=> (deploy "[path-to-war/ear-file]")

### Undeploy application:

    tomee-cli.core=> (undeploy "[path-to-tomee]" "[war/ear-file]")
    tomee-cli.core=> (undeploy "[war/ear-file]")

### Add new mail resource in tomee.xml:

    tomee-cli.core=> (add-new-mail-resource :path "[TOMEE_HOME]" :id "[id-to-resource]" :host "[host-to-email-server]" :port "[port-to-email-server]" :protocol "[protocol-to-email-server]" :auth "[true/false]" :user "[username]" :password "[password]")

The parameters don't have ordenation. You need only specify the key, like the sample.

:port has 25 as default value.

:password has "" as default value

:path has TOMEE\_HOME as default value

### Add new datasource in tomee.xml:

    tomee-cli.core=> (add-new-datasource-resource :path "[TOMEE_HOME]" :id "[id-to-resource]" :jdbc-drive "[jdbc-drive]" :jdbc-url "[jdbc-url]" :username "[username]" :password "[password]" :jta-managed "[jta-managed]"])

The parameters don't have ordenation. You need only specify the key, like the sample.

:jta-managed has true as default value.

:path has TOMEE\_HOME as default value.