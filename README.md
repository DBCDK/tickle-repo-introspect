# Tickle-Repo-Introspect
The purpose of this project is to allow introspection of the tickle repo.

### Configuration

**Environment variables**

* INSTANCE is used to indicate which environment the service is deployed to making it easier to see if you are on staging or production.

### API
The service only exposes the REST API under `/api`. The root page (`/`) is a static page
linking to Introspect, which replaces the old GUI.

### GUI (disabled)
The old React GUI is no longer built or served, but the code is kept in
`tickle-repo-introspect-gui` in case it is needed again. To bring it back:

1. Add `<module>tickle-repo-introspect-gui</module>` back to `<modules>` in the root `pom.xml`.
2. Add the `tickle-repo-introspect-gui` dependency (version `${project.version}`) back to
   `tickle-repo-introspect-api/pom.xml`.
3. Move `tickle-repo-introspect-gui/webapp/index.html` back to
   `tickle-repo-introspect-api/src/main/webapp/index.html` (replacing the landing page), and copy
   `tickle-repo-introspect-gui/development/tickle-repo-introspect.css` next to it.

### Development
**Requirements**

To build this project JDK 1.8 and Apache Maven is required.

To start a local instance, docker is required.

**Scripts**
* clean - clears build artifacts
* build - builds artifacts
* test - runs unit and integration tests
* validate - analyzes source code and javadoc
* start - starts localhost instance
* stop - stops localhost instance

```bash
./clean && ./build && ./test && ./validate && INSTANCE="..." ./start
```

**Web development** (only relevant if the GUI is re-enabled)
When using IntelliJ webpack can be used to create a live development web page.

Go to Configurations and add an npm template.
```
* Package.json: tickle-repo-introspect-gui/package.json
* Command: run 
* Scripts: dev-server
* Node-interpreter: tickle-repo-introspect-gui/node/node
* Package manager: npm
```

Start the docker container and then start the npm configuration. You will now have a react environment which updates automatically every time you make a change in the GUI.

Note that the port in webpack.config.js have to match the port your docker container is using.

### License

Copyright Dansk Bibliotekscenter a/s. Licensed under GPLv3.
See license text in LICENSE.txt
