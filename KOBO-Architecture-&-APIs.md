
# Kobo APIs and Architecture

## Overview

Recall the default system design of the Kobotoolbox
(as per standard docker composition):


![](https://github.com/kobotoolbox/kobo-docker/raw/master/doc/container-diagram.svg)

(Image taken from https://github.com/kobotoolbox/kobo-docker)

***

At the moment, we focus on two system components

- **KoboCAT**: A Django application that serves as an implementation
  of the [OpenRosa API](https://docs.getodk.org/openrosa/), a communication standard for blank forms,
  and completed form instances (submissions).
  It contains lot of legacy code, and the development team thinks about
  how to proceed with this component on the long rund.
- [**kpi**](https://github.com/kobotoolbox/kpi): A Django application, the frontend for KoboToolbox. Here,
  users can create forms, manage projects, view charts, graphs, and
  also can export data. This is what you get at https://kobo.correlaid.org

Due to the history, two APIs exist in the current release:

- https://kc.correlaid.org/api/v1, which is partly legacy and points to
  the kobocat system component.
- https://kobo.correlaid.org/api/v2/, which is newer and talks with the
  frontend (kpi) system component. It is planned that `v2` finally covers
  all capacities of `v1`.






## Comparing capacity of `v1` and `v2` 

[tbc]

## Example requests

[tbc]