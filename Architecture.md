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



