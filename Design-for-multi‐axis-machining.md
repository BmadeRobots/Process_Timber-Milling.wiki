# What are the main restrictions of CNC design?

CNC offers great design flexibility, but there are a few restrictions. These limitations relate to the basic mechanics of the cutting process and mainly concern tool geometry and tool access.

# Tool geometry
Most common CNC cutting tools (end mill tools and drills) have a cylindrical shape and a limited cutting length. 

As material is removed from the workpiece, the geometry of the tool is transferred to a machined part. This means, for example, that the internal corners of a CNC part always have a radius, no matter how small a cutting tool was used.

# Tool access
To remove material, the cutting tool approaches the workpiece directly from above. Features that cannot be accessed in this way cannot be CNC machined.

There is an exception to this rule: undercuts. There’s a section on undercuts towards the end of this article.

We recommend aligning all your model’s features (holes, cavities, vertical walls, etc.) to one of the six principal directions. However, see this rule as a recommendation and not a restriction, as[ 5-axis CNC systems ](https://www.hubs.com/knowledge-base/how-design-parts-cnc-machining/#5-axis)offer advanced workpiece-holding capabilities.

Tool access is also an issue when machining features with a large depth-to-width ratio. To reach the bottom of a deep cavity, for example, you need tools with extended reach. This means a wider range of motion for the end effector, which increases the machine chatter and lowers the achievable accuracy.

It will simplify production if you design parts that can be CNC machined with the tool that has the largest possible diameter and the shortest possible length.