---
layout: post
title: "Two Library Updates That Changed How MinIO Sends Events"
date: 2026-11-22 20:00:00 +0100
series: minio-fork
categories: minio go
permalink: /minio-fork/:year/:month/:day/:title.html
description: >-
  The last eleven vulnerability findings in the MinIO server sat in its AMQP
  and MQTT notification clients. Both fixes were small version bumps, and both
  carried a behaviour change: one can drop delivery confirmations, the other
  starts honouring a proxy variable it used to ignore.
---

After the full console went in, the [MinIO](https://github.com/minio/minio) server had eleven reachable vulnerability findings left, all in two client libraries for bucket notifications. Ten were in [`amqp091-go`](https://github.com/rabbitmq/amqp091-go), which sends events to RabbitMQ, fixed in 1.14.0. One was in [`paho.mqtt.golang`](https://github.com/eclipse-paho/paho.mqtt.golang), which sends them to an MQTT broker, fixed in 1.5.1 ([#35](https://github.com/aursu/minio/pull/35), [#36](https://github.com/aursu/minio/pull/36)). Neither bump moved any other module.

Small bumps still change code. Before taking them I read both diffs for anything that changes behaviour, and each had one thing.

## AMQP: confirmations that can be dropped

MinIO can ask RabbitMQ to confirm every event it publishes. In 1.10, the library handed each confirmation to its listener with a blocking send. In 1.14, a listener that does not take it within five seconds loses it:

```go
// notifyAll broadcasts v to every listener, abandoning any individual send
// that blocks for longer than notifyTimeout so a slow or full listener can
// never wedge the reader goroutine.
```

That would be a problem for a client that publishes several messages and only then reads the confirmations. MinIO does not: for each event it registers a listener with room for one confirmation, publishes once, and waits for that one. The confirmation always fits into the empty slot, so nothing can be dropped. The other big change, automatic reconnection, is off unless a client enables it, and MinIO keeps its own reconnect logic.

## MQTT: a proxy that used to be ignored

For `tcp://` and `mqtt://` brokers, 1.5.0 looked for a proxy only if the lower-case `all_proxy` variable was set. 1.5.1 always asks the environment:

```diff
 case "mqtt", "tcp":
-    allProxy := os.Getenv("all_proxy")
-    if len(allProxy) == 0 {
-        conn, err := dialer.Dial("tcp", uri.Host)
-        …
-    }
-    proxyDialer := proxy.FromEnvironment()
+    proxyDialer := proxy.FromEnvironmentUsing(dialer)
```

The new call reads `ALL_PROXY` as well as `all_proxy`, and honours `NO_PROXY`. So a server whose environment sets only the upper-case `ALL_PROXY` will now reach its MQTT broker through that proxy, unless the broker is listed in `NO_PROXY`. Without any of these variables nothing changes. The note on the update says so for anyone who runs MinIO behind a proxy.

## Tested against real brokers

Reading a diff is not a test of delivery, so I ran both versions of the server against real brokers, [RabbitMQ](https://www.rabbitmq.com) 4.1.4 with publisher confirms on and [Mosquitto](https://mosquitto.org) 2.0.22 at QoS 1:

| Step | Old library | New library |
|---|---|---|
| 20 uploads | 20 events received | 20 events received |
| broker stopped, 1 upload | upload succeeds, "not connected" logged | the same |
| broker started, 5 uploads | 5 events received | the same |

The proxy change was covered by reading the code, not by a run: no proxy variables were set in the test. One small surprise came from CI: the spell checker failed the MQTT pull request because "Mosquitto" looks like a misspelling of "mosquito". It is now a known word.

The details are in the notes on [amqp091-go](https://github.com/aursu/minio/blob/master/fork/notes/13-amqp091-go.md) and [paho](https://github.com/aursu/minio/blob/master/fork/notes/14-paho-mqtt.md). The MQTT pull request also had a CI job wait two hours on a cluster that never came up, so every job in the repository now has a time limit ([#37](https://github.com/aursu/minio/pull/37), [note](https://github.com/aursu/minio/blob/master/fork/notes/15-job-timeouts.md)).

With both merged, `govulncheck` reported no reachable vulnerabilities. It still listed four modules that the server ships with known flaws but never calls, and updating one of them fixed a bug nobody had listed.
