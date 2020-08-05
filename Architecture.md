# PhEMA Workbench Architecture

<p align="center">
  <img src="https://user-images.githubusercontent.com/668093/89356035-a4a2c280-d671-11ea-9890-0ec723da5917.png"/>
</p>

## Overview

The [workbench deployment](https://github.com/PheMA/phema-workbench-deploy) consists of a number of containers that together compromise the application. Each of the components is briefly described here.

## cqf-ruler

[The CQF Ruler](https://github.com/DBCG/cqf-ruler) is an implementation of the FHIR Clinical Reasoning Module. It is essentially a [HAPI FHIR](https://hapifhir.io/) server with a built-in [CQL](https://cql.hl7.org/) engine. It stores FHIR resources in the deployed PostgreSQL instance. CQL is evaluated by submitting a payload to the `$cql` extended operation (see [here](https://github.com/DBCG/cqf-ruler/blob/a3166f0b7d86c44da9e82ad599eeb5163bebd367/r4/src/main/java/org/opencds/cqf/r4/providers/CqlExecutionProvider.java#L227-L238) for the full payload format). For example:

```
curl 'https://workbench.phema.science:4321/fhir/$cql' \
  -H 'Content-Type: application/json' \
  --data-binary '{"resourceType":"Parameters","parameter":[{"name":"code","valueString":"define _: 1 + 1"}]}'
```

## Workbench API

The [Workbench API](https://github.com/PheMA/phema-workbench-api) is the API backend for the PhEMA Workbench. It is a RESTful API server written in Java, and includes [`cql-on-omop`](https://github.com/PheMA/cql-on-omop) and [`elm-utils`](https://github.com/PheMA/elm-utils) as dependencies.

Currently, there are endpoints for running `cql-on-omop`, translating CQL to ELM, and generating a Graphviz DOT representation of a CQL library. The Workbench API is still in the early phases of development. More documentation to follow.

## Workbench App

The Workbench App (code in this repository) is the part of the PhEMA Workbench that runs in the browser. It is primarily written in TypeScript and React, and the code is arranged in a monorepo using a Yarn workspace. See [the main readme](https://github.com/PheMA/phema-workbench-app/blob/master/readme.md) for more information. All packages are contained in the [`/packages`](https://github.com/PheMA/phema-workbench-app/tree/master/packages) directory. The packages are briefly described below.

#### Connection Manager

The [`connection-manager`](https://github.com/PheMA/phema-workbench-app/tree/master/packages/connection-manager) package contains the code responsible for adding and viewing server connections (editing and deleting are still TODO). The interface for the `ConnectionManager` React component is:

```ts
interface ConnectionManagerProps {
  connections: Connections;
  setConnections: (connections: Connections) => void;
}
```

See all package type definitions [here](https://github.com/PheMA/phema-workbench-app/blob/5b366327bbaad6ca51e7f6dfc775b0262b3ff068/packages/connection-manager/src/module.d.ts).

#### CQL Editor

The [`cql-editor`](https://github.com/PheMA/phema-workbench-app/tree/master/packages/cql-editor) package exports the CQL code editor component, which uses [Monaco](https://microsoft.github.io/monaco-editor/).

#### FHIR Utils

The [`fhir-utils`](https://github.com/PheMA/phema-workbench-app/tree/master/packages/fhir-utils) package contains utilities for working with FHIR servers and data.

#### Phenotype Visualizer

The [`phenotype-visualizer`](https://github.com/PheMA/phema-workbench-app/tree/master/packages/phenotype-visualizer) package contains the very early stages of the browser part of the phenotype visualization code.

#### Terminology Manager

See dedicated wiki page.

#### Terminology Utils

The [`terminology-utils`](https://github.com/PheMA/phema-workbench-app/tree/master/packages/terminology-utils) package contains utility functions for working with FHIR terminologies and OMOP concept sets.

#### Workbench App

The [`workbench-app`](https://github.com/PheMA/phema-workbench-app/tree/master/packages/workbench-app) is the main entry point. It contains the main outer component mounted into the DOM.

#### Workbench Common

The [`workbench-common`](https://github.com/PheMA/phema-workbench-app/tree/master/packages/workbench-common) package contains components that are shared between multiple other packages.

## CORS Proxy

The CORS proxy is an instance of [`cors-anywhere`](https://github.com/Rob--W/cors-anywhere) and is mainly to support querying the VSAC FHIR server, which unfortunately is not correctly configured to handle cross-origin requests.

To use the CORS proxy, just add the desired URL as a suffix in the request:

```js
fetch('https://cors.phema.science:4321/http://cts.nlm.nih.gov/fhir')
  .then(response => console.log(response))
```

## Workbench Ingress

The ingress is a simple Nginx reverse proxy that forwards requests to the appropriate service depending on the URL.
