Original issue: https://github.com/aws/aws-cdk/issues/23216

Forked to remind myself to eventually revisit/contribute internally. 

Current solution (which only lacks one approval right now) implements the new distributed mode for the step function Map state as a separate state from inline mode. There are a few problems: 
1. Representing the distributed map as a separate state involves creating a new L2 construct instead of modifying the existing [map construct](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_stepfunctions.Map.html). Creating a new L2 construct requires a more intensive review/design process and that means waiting for the step function teams to get around to it and that's just slow and I'm impatient. 
2. This doesn't line up with [current documentation](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-asl-use-map-state-distributed.html). If the states should be considered separate these docs should reflect that.
3. The Map L2 construct should be renamed to InlineMap if distributed mode is it's own state. Still, w/overlapping parameters modifying the existing constructs makes it easier for users who've already created internal representations of the construct in diff. languages to switch over and use the distributed mode. 
4. Modifying the existing Map L2 construct will be easier to get support for also adding these changes to CDKv1. Self-interest.

Not really sure which way is best in the long run if both could be implemented just as fast. Prefer modifying existing construct mainly for selfish reasons. 
