# Development

With **Maven 3.9.6 or newer**, `mvn -B -ntp clean verify` creates `target/notify-plugin.hpi`. Pushing a tag such as `v1.1` builds, tests and publishes that version.

CI tests the minimum Jenkins version, current LTS and current weekly on Java 21, plus current LTS on Java 25. Renovate dependency updates and Dependabot security updates merge automatically after required checks pass, including major, minor, patch, pin and digest updates. Branch protection requires current-base CI and security checks.


The internal plugin ID stays `notify-plugin`, so existing job configurations keep working.

## Template variables

* **`jenkins`** - instance of [`jenkins.model.Jenkins`](https://javadoc.jenkins.io/jenkins/model/Jenkins.html)
* **`build`** - instance of [`hudson.model.AbstractBuild`](https://javadoc.jenkins.io/hudson/model/AbstractBuild.html)
* **`env`** - instance of [`hudson.EnvVars`](https://javadoc.jenkins.io/hudson/EnvVars.html) corresponding to the current build process


In addition, **`json( Object )`** helper function is available, rendering any `Object` provided as JSON.

For example:

    {
      "items":       ${ json( jenkins.allItems ) },
      "computers":   ${ json( jenkins.computers.collect{ it.displayName }) },
      "moduleRoots": ${ json( build.moduleRoots )},
      "artifacts":   ${ json( build.artifacts )},
      "env":         ${ json( env ) },
      "properties":  ${ json( [ system: System.properties.keySet(), env: env.keySet() ]) }
    }
