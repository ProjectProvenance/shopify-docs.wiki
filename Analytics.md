
## Current Implementation

Compare buying behavior of visitors that viewed the story to visitors that didn't view the story.

6 of 35 total visitors hit the buy button:
![Direct Conversion](img/ana_direct_conv.png)


4 of 35 total visitors hit the buy button after viewing the story:
![Indirect Conversion 1](img/ana_indirect_conv.png)
![Indirect Conversion 2](img/ana_indirect_conv2.png)

### Issue with this setup

People explore before they buy. We don't track product IDs, hence we don't know if story viewed was on bought product.

![Page Behavior](img/ana_behave.png)

## Ideas

### Product specific tracking

Create funnels for every product.

Problems:
- difficult to set up in GA.

### A/B Test

Create a control group (e.g. 10%) that don't see the story. Use control group to compare buying behavior.

Problems:
- public communication, not all visitors will see the announced feature.