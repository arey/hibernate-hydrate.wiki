## Why?

As mention in the Hibernate javadoc, a **LazyInitializationException** indicates an access to *unfetched data outside of a Hibernate session context*. For example, when an uninitialized proxy or a collection is accessed after the session was closed, or after the object has been detached from the session.

To solve this problem, you may **prefetch all properties** you need before the session is closed or use the [OpenSessionInView pattern](https://community.jboss.org/wiki/OpenSessionInView). In the first case, you can manually call the appropriate field **getter** or use the **fetch join** keyword in JPQL or HQL queries.

The Hibernate hydrate project helps developer to automatically resolve uninitialized proxies.
A single helper class, or 2 if you are using full JPA with Hibernate as provider.

## When?

* [OpenSessionInView pattern](https://community.jboss.org/wiki/OpenSessionInView) could not be used if your system is based on web service or AJAX-bases web client.
* As much as it is possible, use fetch join to initialize associations along with their parent objects using a single select clause.

## Resources

* [Building the project](wiki/Build)

![Build on CloudBees](http://javaetmoi.com/wp-content/uploads/2012/03/CloudBees-Button-Built-on-CB-1.png)

* BuildHive status : [![Build Status](https://buildhive.cloudbees.com/job/arey/job/hibernate-hydrate/badge/icon)](https://buildhive.cloudbees.com/job/arey/job/hibernate-hydrate/)