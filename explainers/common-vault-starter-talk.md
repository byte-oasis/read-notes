# common-vault-starter talk

## Notes: Before you start

- Blue text is a cue for you. Don’t read it aloud.
- HikariCP: hi-KAH-ree C P
- application.yml: application dot yammel
- vault://: vault colon slash slash
- SQL: sequel, or S Q L

## common-vault-starter
> Introduce yourself, then start.

Hello everyone. Today I want to show you a small Spring Boot starter, and the problem it solves.

The question is simple: what happens to a running app when its database password changes?

## One night, new logins start to fail
> Point at the red cross when you say “refuses it”.

This Spring Boot app works perfectly. At startup it asked Vault for its database password, and gave that password to its connection pool.

Then, one night, Vault changed the password. That’s Vault’s job: a password that changes often is worth less if it leaks.

Connections that are already open keep working. But the next new one logs in with the old password, and PostgreSQL refuses it.

Nobody deployed anything. Nobody changed any code. And the usual fix is a restart.

## Three questions for this talk

So this talk is about a small starter that removes that restart.

What does it do? How does it plug into Spring Boot? And why is it built the way it is?

## The token has a clock
> Follow the bar to the red line.

Let’s start with Vault itself. It’s a separate service with one main job: to hand out secrets to the right callers.

First, the app proves who it is, for example with a certificate. Vault answers with a token, and the app shows that token on every later request.

The token has a clock. It can be renewed, but only up to a maximum lifetime. After that, the app has to log in again.

## Vault manages database logins in two ways
> Left side first, then right.

Then there are database passwords. Vault offers two ways to manage them.

With a static role, the database user stays the same, and Vault changes its password on a schedule.

With a dynamic role, Vault creates a brand new user for the app. It comes with a lease: a time limit that can be extended for a while, and then ends.

So an app that uses Vault lives with two clocks: one on its token, and one on its database login.

## Spring Vault stops before the pool
> Slow down for gap three.

You don’t have to talk to Vault by hand. Spring Vault is the client library: it logs in, renews the token, and keeps track of leases.

Spring Cloud Vault sits on top. You import vault://, and secrets show up as ordinary properties, like the datasource password.

That’s enough to start an app. But keeping it running for months leaves three gaps.

Gap one: when a token finally ends, nobody logs in again until the next request to Vault.

Gap two: a static role has no lease, so Spring Vault sets no timer for the next password change.

Gap three is the big one. The pool copied the password when it was created. Updating a property later doesn’t change that copy.

## The starter listens, decides and swaps

common-vault-starter fills those three gaps, and tries to do nothing else.

It listens to Spring Vault’s events. It decides when a login needs replacing. And it swaps the new login into the running pool.

It doesn’t renew tokens, and it doesn’t renew leases. If two components both did that, they’d get in each other’s way.

That’s the first design decision: build on Spring Vault, don’t replace it.

But how does a library get into your app at exactly the right moments? For that, we need a quick tour of Spring Boot itself.

## Spring Boot starts in a fixed order
> Walk from left to right.

When you call SpringApplication.run, things happen in a fixed order.

First, Boot prepares the environment. It reads your application.yml, and follows every spring.config.import. No application beans exist yet.

Next, it collects bean definitions. These are recipes, not objects. Your own classes come first, then auto-configuration.

Then it creates the beans, one by one, in the order their dependencies require.

And finally, the app is ready for traffic.

A library can hook into these stages, and this starter uses three: before beans, while choosing beans, and while creating them.

## Auto-configuration: a list and some questions

Auto-configuration can look like magic. Really, it’s a text file and some if-statements.

A starter ships a file that lists its configuration classes. Boot reads that file from every jar on the classpath.

Each class, and each bean in it, can carry conditions. Is this library present? Is this property set? Has the app already defined its own version?

If every answer is right, the bean is registered. If not, it’s skipped.

## The starter registers only what you need
> Point at each highlighted part of the code.

Here’s ours, shortened. Without Spring Vault on the classpath, nothing loads. Without the database setting, there are no database beans.

Then a custom condition picks the strategy. A static role gets the refresher. A dynamic role gets the rotator. Never both.

ConditionalOnMissingBean is the polite part. If you define your own pool updater, ours steps aside.

And order matters. This runs after Spring Vault’s configuration, because it needs those beans, and before Boot’s own DataSource configuration.

## Every bean passes through a series of gates

Now, the life of a single bean. Spring doesn’t just call new. It walks each bean through a series of gates.

The constructor runs, and the dependencies are handed in.

Then comes initialization. If the bean implements InitializingBean, Spring calls afterPropertiesSet.

Next, bean post-processors get a look. They can adjust any bean, or even replace it. This is how Spring adds transactions and other proxies.

Once all the regular singletons exist, a bean can get one more call: afterSingletonsInstantiated.

And at shutdown, destroy lets it clean up after itself.

Each gate comes with a different guarantee. Choosing the right one is a big part of designing a starter.

## Each part waits at the gate it needs
> Pause after “three in the morning”.

So where does our starter stand?

The credential holder works in its constructor. It reads the first login, gives it to the pool, and fails right there if something is missing. A broken setup stops the app at startup, not at three in the morning.

The refresher and the rotator use afterPropertiesSet. Everything they depend on is ready, so they can start listening.

The retry hook is a bean post-processor, for a precise reason. It has to wrap the pool’s login step before the pool starts.

The token watcher waits until all the singletons exist, so everyone who wants to hear about a new token is already in place.

And destroy stops the timers and removes the listeners, so nothing keeps running after shutdown.

## A lease can be renewed or rotated

There’s one decision for which even the first bean would be too late.

Spring Vault can track a dynamic role’s lease in two ways. Renew means: extend it while you can, then let it end. Rotate means: replace it before it ends.

## The choice has to be made during the import
> Top row is the problem, bottom row the fix.

Spring Cloud Vault picks Renew, and it does so during the import, before any of our beans exist.

If a bean registered the role again as Rotate, there would be two leases, and two database users, for one app.

So the starter hooks into the import itself. Its location resolver claims the plain vault:// import, and switches the role to Rotate before the first read.

Other imports, like a key-value path, pass straight through, untouched.

## Static role: read again after the change

Let’s watch it run. First, a static role, changing on schedule.

The refresher reads the password, and Vault adds a useful number: how many seconds are left until the next change.

So it sets a timer for that moment, plus two seconds. And it never waits longer than five minutes, in case the schedule moves.

The timer fires. It reads again, and this time the password is different.

## Then swap the login in the live pool

Now, the swap. HikariCP lets you change the login of a running pool, so new connections use the new password.

Idle connections are closed. Busy ones finish their work, and close when they’re returned. No query is cut off.

Why not build a second pool, and switch over? Because the whole app already holds a reference to this one. Changing it in place is simpler.

## When the timer is wrong, the database tells us
> Follow the numbers 1 to 4.

But what if someone changes the password by hand? Now the timer is wrong.

The next new connection is refused. PostgreSQL returns an error code that starts with 28, which means the login failed.

This is why the login step was wrapped. The wrapper catches that one error, and asks the refresher to read Vault right now.

It gets the new password, and tries the login once more. The caller just sees a connection that took a little longer.

## The retry has limits, and a price

The limits are deliberate. One retry. Only logins, never SQL. And at most one of these reads every ten seconds, so failures can’t flood Vault.

There is a price. The caller waits while Vault answers. So Vault’s timeouts must add up to less than the pool’s timeout. By default, that’s 20 seconds against 30.

## Dynamic role: a new user takes over

With a dynamic role, the story is more like a relay race.

Vault creates user A. Spring Vault keeps extending its lease for as long as Vault allows.

Near the end, because we chose Rotate, Spring Vault asks for a replacement. Vault creates user B, and for a short time both exist.

The rotator hears the event, and passes user B to the pool. It’s the same swap as before.

## If Vault is down, wait longer each time

If Vault is down at that moment, the rotator keeps user A and tries again. It starts at about 30 seconds, then waits longer each time, up to 5 minutes.

That way, a struggling Vault isn’t hit by constant retries.

There is a limit, though. If the outage lasts longer than user A, new connections fail until Vault is back.

## The token: log in again before it’s needed

Underneath all of this is the token. Without it, nobody can read anything from Vault.

Spring Vault renews it, until one day Vault says no. The maximum lifetime is over, and the token is dropped.

The watcher hears that, and asks for a new login straight away. The next read finds a fresh token waiting.

A network error is different. The token may still be good, so the starter keeps it, and lets the next renewal try again.

## Never do slow work inside someone else’s lock

One subtle detail. The login event arrives while Spring Vault is still holding its login lock. So the watcher passes the work to its own thread, and gets out of the way.

## Five choices, and what each one costs
> One row at a time. Don’t rush.

Let’s step back. Every choice here buys something, and costs something.

Building on Spring Vault avoids doing the work twice, but it ties us to the order of its events.

Hooking into the import avoids a second lease, but it extends a Spring Cloud class, so upgrades need testing.

A timer plus one retry covers planned and surprise changes, but sometimes a caller has to wait.

Changing the live pool keeps queries running, but a connection held for hours keeps its old login.

And one role with one pool keeps it simple, but apps with several databases aren’t covered.

## Setup takes one import and a few settings

To use it, add the dependency, import vault://, turn on the database settings, and name your role. The rest has defaults.

Know the limits too. It’s tested with PostgreSQL and HikariCP. And there are no metrics yet, so watch the logs.

## What to remember
> Slow down. This is the summary.

If you remember one thing, make it this. Spring Vault talks to Vault. The starter listens, decides, and swaps.

And if you write a starter of your own: do early what must be early, use conditions to stay out of the way, and pick the gate whose guarantee you need.

## The password changes. The app keeps running.
> Smile, pause, then invite questions.

The password changes. The app keeps running.

Thank you. I’m happy to take questions.

## Notes: Likely questions

> Does a swap break running queries?

No. Busy connections finish their work and close when they are returned to the pool. A connection held for hours keeps its old login until then.

> What if Vault is down when a login must change?

The app keeps its current login and keeps retrying. If that login ends before Vault is back, new connections fail until it returns.

> Can I use a pool other than HikariCP?

Yes, if you provide your own DatabaseCredentialUpdater bean. The refused-login retry is only available with HikariCP.

> Does it support several databases?

Not today. It manages one role and one pool per app.

> Is the first dynamic retry always after 30 seconds?

That is the design. From reading the code, one failure can be counted twice, which would make the first wait 60 seconds. We have not reproduced it yet.

> How do I know that it works in production?

Watch the logs, or listen for the DatabaseCredentialsRotatedEvent. There are no metrics or health checks yet.
