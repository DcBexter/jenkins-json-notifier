<h1 align="center"><img src="assets/logo.png" alt="Jenkins JSON Notifier" width="800"></h1>

<p align="center">
<a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/DcBexter/jenkins-json-notifier?label=Version" alt="Version"></a>
<a href="../../actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/DcBexter/jenkins-json-notifier/ci.yml?branch=master&amp;label=Build" alt="Build"></a>
<a href="../../actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/DcBexter/jenkins-json-notifier/codeql.yml?branch=master&amp;label=Security" alt="Security"></a>
<a href="../../releases"><img src="https://img.shields.io/github/downloads/DcBexter/jenkins-json-notifier/total?label=Downloads" alt="Downloads"></a>
<a href="https://ko-fi.com/DcBexter"><img src="https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=kofi&amp;logoColor=white" alt="Ko-fi"></a>
</p>

<p align="center"><b>Jenkins plugin that sends a JSON message to an address of your choice after a successful build</b></p>

## Install

1. In Jenkins, open **Manage Jenkins → Plugins → Advanced settings**.
2. Under **Deploy Plugin**, paste this address into **URL** and click **Deploy**:

   ```text
   https://github.com/DcBexter/jenkins-json-notifier/releases/latest/download/notify-plugin.hpi
   ```

3. Restart Jenkins.

**Updates:** Repeat these steps, the address always delivers the latest version. Jenkins does not announce new versions of this plugin. To hear about them, choose **Watch → Custom → Releases** on GitHub.

## How to use it

1. Open a Freestyle job and choose **Configure**.
2. Under **Post-build Actions**, add **Publish HTTP POST notification** and enter the receiving address as **Notify HTTP URL**.
3. Save. The next successful build sends its job name, build number, result and link, plus Git branch and commit if available.

![Settings of the post-build action](screenshots/jenkins-notify-plugin.png)

## Change the message

Edit it under **Notify template**. It is a [Groovy template](https://groovy-lang.org/templating.html). You can use `jenkins`, `build` and `env` in it, and `json( … )` turns any value into JSON:

```text
{
  "job":       ${ json( build.project.name ) },
  "artifacts": ${ json( build.artifacts ) },
  "env":       ${ json( env ) }
}
```

An administrator has to approve your own templates once under **Manage Jenkins → In-process Script Approval**. They run as code on the Jenkins server, so approve only what you trust. [Security notes](SECURITY.md)

## Good to know

- **Requirements:** Jenkins 2.580.3 or newer on Java 21 or 25.
- **Receiver:** It must answer with **HTTP 204**.
- **Not supported:** Pipeline jobs and messages about failed builds.

---

[Apache 2.0 License](LICENSE) · [Report a problem](../../issues) · [For developers](CONTRIBUTING.md) · Based on [cloudnative/jenkins-notify-plugin](https://github.com/cloudnative/jenkins-notify-plugin) · [More software](https://dcbexter.github.io/en/)
