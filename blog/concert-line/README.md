# The scanner got faster. Why is the line still growing?

**Christian Nkimbeng** · Published December 30, 2026 · 3 min read

You’re outside a concert in South Philly. Your friend texts, “How long till you get in?” You look at the 600 people in line, yourself included and type “six minutes.”

The guy running the door looks at the exact same line and says fifteen.

I’d take both bets.

![Concert tickets and a scanner at the entrance to a show](./cover.webp)

## First, a little bad news for the guy at the door

One scanner used to let 40 people in every minute. Now it handles 50. That’s a 25% improvement, and somebody in the group chat is already taking credit.

Meanwhile, 60 people join the line every minute. Walk away for a ten-minute phone call and come back to 100 more people waiting. The scanner really did get faster. The line really did get longer.

Now they open a second lane. Between them, the scanners let in 100 people a minute. There are 600 waiting when both lanes start working, and you’re at the back.

## Six minutes for you. Fifteen for the line.

Assume everyone waits in one line and takes the next available scanner. Nobody cuts. At 100 people a minute, the first 600 get through in six minutes. You’re inside, looking for your friends.

**Turn around.** In those six minutes another 360 people showed up. They’re all still outside.

![At minute zero 600 people are waiting. At six minutes 360 remain. At fifteen minutes the queue is empty.](./diagram.svg)

Every minute, 100 go in and 60 join. That leaves room for 40 people from the backlog. Divide 600 by 40 and you get fifteen minutes. That’s when someone can walk up and go straight in.

Here’s the calculation I’d put in a little monitoring script. Try changing 100 to 50.

```python
def minutes_to_clear(waiting, arrivals, capacity):
    if waiting == 0:
        return 0
    if capacity <= arrivals:
        return float("inf")
    return waiting / (capacity - arrivals)

print(minutes_to_clear(600, 60, 100))  # 15.0
```

## Which clock is your dashboard showing?

Imagine those tickets are paid orders flowing through Kafka. A worker reads each order and writes it to a warehouse. Support wants to know when one customer’s order will appear. The engineer on call wants to know when the whole pipeline will catch up.

Kafka gives you a useful clue called **consumer lag**. For each partition, compare the end offset with the offset your consumer group has committed. That gap is measured in offsets. You still need a clock to answer either person.

I’d trace one order from payment time to the moment it becomes visible in the warehouse. Then I’d look at the gap on each partition over several minutes. If the workers commit before the warehouse write finishes, lag can look great while support is still hitting refresh.

And if just one partition is falling behind, I’d check which orders land there before adding workers. Within a typical consumer group, only one worker at a time can own that partition. Opening another door won’t help if every ticket says “Use gate B.”

My first question when someone asks for an ETA now is simple. **Are you waiting for your order, or for the line to disappear?**

## Further reading

The public preview of Vu Trinh’s [article on nine data processing problems](https://vutr.substack.com/p/data-engineering-system-design-9-4c5), published May 5, 2026, got me thinking about throughput. For the distinction between offsets and time, see [Confluent’s guide to monitoring consumer lag](https://docs.confluent.io/platform/current/monitor/monitor-consumer-lag.html).
