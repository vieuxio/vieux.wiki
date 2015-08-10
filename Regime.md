A _Regime_ is a stateful institution that deals with all the aspects of a specific purpose in an application. They breed, keep state of, and operate on _Stereotypes_. For complex task that would span different responsibilities, a _Regime_ should negotiate with other _Regimes_, preferably over _Diplomats_. Although they are responsible for keeping application state of a specific purpose, _Regimes_ don’t necessarily involve in persisting that state. For persistence, _Regimes_ should delegate to _Undertakers_.

It’s worth mentioning that in very complex applications the developer may choose to implement two layers of _Regimes_ on top of each other.

UI Applications often need to keep a global state for application life cycle management. We recommend using a _GlobalRegime_ for this purpose.