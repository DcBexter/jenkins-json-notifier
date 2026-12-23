Jenkins JSON Notifier
====================

[![Build](https://img.shields.io/github/actions/workflow/status/DcBexter/jenkins-json-notifier/ci.yml?branch=master&label=Build)](../../actions/workflows/ci.yml)
[![Security](https://img.shields.io/github/actions/workflow/status/DcBexter/jenkins-json-notifier/codeql.yml?branch=master&label=Security)](../../actions/workflows/codeql.yml)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/DcBexter)

Jenkins plugin sending a POST request after a successful Freestyle build, with a configurable JSON payload. The endpoint must return **HTTP 204**.

The default payload contains the job name, build number, result and URL, plus Git branch and commit SHA when those environment variables exist.
 
Being a configurable [Groovy template](https://groovy-lang.org/templating.html), it can include other Jenkins, job or build details. Custom templates require administrator approval under **Manage Jenkins > In-process Script Approval**, including templates saved before upgrading. They execute trusted code on the controller; see [security notes](SECURITY.md).

![Post-build action with JSON payload submitted as POST request](screenshots/jenkins-notify-plugin.png "Post-build action with JSON payload submitted as POST request")

JSON payload is rendered as a [Groovy template](http://groovy.codehaus.org/Groovy+Templates), having the following variables in scope:
 
* **`jenkins`** - instance of [`jenkins.model.Jenkins`](https://javadoc.jenkins.io/jenkins/model/Jenkins.html)
* **`build`** - instance of [`hudson.model.AbstractBuild`](https://javadoc.jenkins.io/hudson/model/AbstractBuild.html)
* **`env`** - instance of [`hudson.EnvVars`](https://javadoc.jenkins.io/hudson/EnvVars.html) corresponding to the current build process

Example of a received notification (historical screenshot):

![RequestBin for a JSON payload](screenshots/request-bin.png "RequestBin for a JSON payload")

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

### Installing the plugin

Requires **Jenkins 2.580.3 or newer** on **Java 21 or 25**.

Open **Manage Jenkins > Plugins > Advanced settings > Deploy Plugin**, paste this address into **URL**, choose **Deploy** and restart Jenkins:

    https://github.com/DcBexter/jenkins-json-notifier/releases/latest/download/notify-plugin.hpi

Install the declared dependencies when prompted. The internal plugin ID remains `notify-plugin`, so existing job configuration keeps its identity. Pipeline jobs are not supported.

**Updating:** the same address always delivers the latest version, so repeat the step above. Jenkins does not announce new versions itself, because the plugin is not in the official Jenkins update center. To be notified, choose **Watch > Custom > Releases** on GitHub.

### Building and releasing

With **Maven 3.9.6 or newer**, `mvn -B -ntp clean verify` creates `target/notify-plugin.hpi`. Pushing a tag such as `v1.1` builds, tests and publishes that version.

CI tests the minimum Jenkins version, current LTS and current weekly on Java 21, plus current LTS on Java 25. Renovate dependency updates and Dependabot security updates merge automatically after required checks pass, including major, minor, patch, pin and digest updates. Branch protection requires current-base CI and security checks.

Originally based on [cloudnative/jenkins-notify-plugin](https://github.com/cloudnative/jenkins-notify-plugin). Apache-2.0 license retained.
