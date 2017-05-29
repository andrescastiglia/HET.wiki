An enterprise is using Messaging to integrate applications.

What will the messaging system do with a message it cannot deliver?

![](http://www.enterpriseintegrationpatterns.com/img/DeadLetterChannelSolution.gif)

When a messaging system determines that it cannot or should not deliver a message, it may elect to move the message to a Dead Letter Channel.

The specific way a Dead Letter Channel works depends on the specific messaging system’s implementation, if it provides one at all. The channel may be called a “dead message queue” _Monson_ _Haefe_, _p_._125_ or "dead letter queue". _MQSeries_, _Dickman_, _pp_._28_-_29_ Typically, each machine the messaging system is installed on has its own local Dead Letter Channel so that whatever machine a message dies on, it can be moved from one local queue to another without any networking uncertainties. This also records what machine the message died on. When the messaging system moves the message, it may also record the original channel the message was supposed to be delivered on.

```
using Het.Common;
using System;

namespace Dummy
{
    [Component]
    public class Class6
    {
        [Service("channel1", Deadletter ="deadletter_channel")]
        public void Run([Command] Command command)
        {
            //do nothing   
            throw new Exception("Houston!");
        }
    }
}
```