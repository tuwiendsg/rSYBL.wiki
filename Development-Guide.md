If you want to help improve rSYBL, or create your own decision/planning algorithms, enforcement mechanisms or monitoring mechanisms, you can easily create plugins for rSYBL, and use the **<a href="https://github.com/tuwiendsg/rSYBL/tree/master/rSYBL-control-service-pom/rSYBL-cloud-application-dependency-graph">cloud-application-dependency-graph</a>**, which is the knowledge-base shared among rSYBL components.

## Using the <i>cloud application dependency graph</i>
For getting or transmitting any kind of information to the rest of the rSYBL components, you need to use the <i>cloud application dependency graph</i> component. It contains a DependencyGraph class, which offers interface in the entire information connected to current service (e.g., list all requirements, list all capabilities, search service parts, add service parts, add relationships). Examples of populating the dependency graph, and working with the different concepts in this component are provided in <a href="https://github.com/tuwiendsg/rSYBL/blob/master/rSYBL-control-service-pom/rSYBL-cloud-application-dependency-graph/src/main/java/at/ac/tuwien/dsg/csdg/Main.java">here</a>.

***
## Creating new decision/planning algorithms

***
## Creating new enforcement mechanisms

***
## Creating new monitoring mechanisms