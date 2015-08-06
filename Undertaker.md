A *Regime* is a stateful institution that deals with all the aspects of a specific purpose in an application. They breed, keep state of, and operate on *Stereotype*s. For complex task that would span different responsibilities, a *Regime* should negotiate with other *Regime*s, preferably over *Diplomat*s. Although they are responsible for keeping application state of a specific purpose, *Regime*s don’t necessarily involve in persisting that state. For persistence, *Regime*s should delegate to *Undertaker*s.

It’s worth mentioning that in very complex applications the developer may choose to implement two layers of *Regime*s on top of each other.

UI Applications often need to keep a global state for application life cycle management. We recommend using a Global*Regime* for this purpose.
