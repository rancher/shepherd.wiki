Wrangler is a framework for using controllers. Controllers wrap clients, informers, and listers into a simple, usable controller pattern that promotes some good practices.

Wrangler provides a code generator that will generate the clientset, informers, and listers, as well as
a controller per resource type.

Wrangler resource creation is wrapped in a test session call. Like other clients in Shepherd, a test session is passed to the different interface create calls in Wrangler so that test cleanup will occur in the event of an error or at the end of a test.
