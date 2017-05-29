Many messages passing through an integration solution consist of multiple elements. For example, an order placed by a customer consists of more than just a single line item. As outlined in the description of the Content-Based [Router](Router), each line item may need to be handled by a different inventory system. Thus, we need to find an approach to process a complete order, but treat each order item contained in the order individually.

How can we process a message if it contains multiple elements, each of which may have to be processed in a different way?

![](http://www.enterpriseintegrationpatterns.com/img/Sequencer.gif)

Use a Splitter to break out the composite message into a series of individual messages, each containing data related to one item.

Use a Splitter that consumes one message containing a list of repeating elements, each of which can be processed individually. The Splitter publishes a one message for each single element (or a subset of elements) from the original message.

```
using Het.Common;

namespace Dummy
{
    [Component]
    public class Class2
    {
        [Splitter("channel1", "channel2")]
        public string[] Run([Request] Request request)
        {
            return request.Message.Split('|');
        }
    }
}
```