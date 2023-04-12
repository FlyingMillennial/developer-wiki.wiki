Tuning production software is hard because you need two things that typically don't exist in one brain, or even on one team:

- Knowledge of how to tune an application; memory, CPU, thread pooling, connection pooling, etc. as well as how those resources and settings are effected by different loads on an application.

- Knowledge of the application itself and it's usage patterns. Which requests use threads?  Which requests reach out to databases and other services?  Which request require a lot of CPU?

...to design a good approach to tweaking configuration and testing the effects of those changes, you need to be able to leverage both items.  Since those folks typically exist on different teams, that's challenging.