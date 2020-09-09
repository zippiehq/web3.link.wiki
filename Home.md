# Zippie pages (Interplanetary Decentralised Pages)

* Pages must start with `<!DOCTYPE html>`
* Must contain a `<html>` tag with a `idp` attribute or `🌎 ` attribute
* Must contain` <meta charset="utf-8" /> `in HEAD tag as first thing
* Must contain `<script async src="/v0.idp-framework.eth/main.js"></script>` in beginning of HEAD after the <meta
* Must NOT contain external stylesheets
* Must NOT contain any other `<script>` tags, nor inline scripts, or inline event handler scripts (on* attributes) or javascript: links
* All scripts are considered by be running asynchronously (not blocking main thread)
* Page author scripts can be loaded with `<idp-script src="path"></idp-script>` which will run in a sandboxed Web Worker with document.body being the idp-script HTML element