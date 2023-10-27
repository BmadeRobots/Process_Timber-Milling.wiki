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

# General CNC Guidelines

A challenge that frequently comes up while designing a part for CNC machining is that no industry-wide specific standards exist. CNC machine and tool manufacturers continuously improve the technology’s capabilities, expanding the limits of what is possible. The table below summarizes recommended and feasible values for the most common features encountered in CNC machined parts. 

## Cavities and pockets

## Internal edges

## Thin walls

## Holes

## Threads

## Small features

## Tolerances

# CNC machine setups and parts orientation

Tool access is one of the main design limitations in CNC machining. To reach all surfaces of the model, the workpiece has to be rotated multiple times. 

Whenever the workpiece is rotated, the machine has to be recalibrated and a new coordinate system has to be defined.

While designing, it is important to consider machine setups for two reasons:

The total number of machine setups affects the cost. Rotating and realigning the part requires manual work and increases total machining time. This is often acceptable if the part needs to be rotated up to three or four times, but anything above this limit is excessive.
To achieve maximum relative positional accuracy, two features must be machined in the same setup. This is because the new calibration step introduces a small (but non-negligible) error.

# What is 5-axis CNC machining?
A 5-axis CNC machine moves cutting tools or parts along five axes at the same time.  Multi-axis CNC machines can manufacture parts with complex geometries, as they offer two additional rotational axes. These machines eliminate the need for multiple machine setups.

## What are the advantages and limitations of 5-axis CNC machining?
Five-axis CNC machining allows the tool to remain constantly tangential to the cutting surface. The tool paths can be more intricate and efficient, resulting in parts with better surface finish and lower machining times.

That said, 5-axis CNC has its limitations. Basic tool geometry and tool access limitations still apply (for example, parts with internal geometries cannot be machined). Moreover, the cost of using such systems is higher.

## CNC machining undercuts
Undercuts are features that cannot be machined using standard cutting tools, as some of their surfaces are not accessible directly from above.

There are two main types of undercuts: T-slots and dovetails. Undercuts can be one-sided or double-sided and are machined using special tools.

T-slot cutting tools are made of a horizontal cutting blade attached to a vertical shaft. The width of an undercut can vary between 3mm and 40mm. We recommend using standard sizes for the width (i.e. whole millimeter increments or standard inch fractions), as it is more likely that an appropriate tool is already available. 

For dovetail cutting tools, the angle is the defining feature size. Both 45- and 60-degree dovetail tools are considered standard. Tools with an angle of 5-, 10- and up to 120-degree (at 10 degree increments) also exist but are less commonly used.

## Undercut design for CNC machining

When designing parts with undercuts on internal walls, remember to add enough clearance for the tool. A good rule of thumb is to add space equal to at least four times the depth of the undercut between the machined wall and any other internal wall.

For standard tools, the typical ratio between the cutting diameter and the diameter of the shaft is 2:1, thereby limiting the cutting depth. When a non-standard undercut is required, it is common practice for machine shops to manufacture their own custom undercut tools. This can add to lead time and cost, so avoid it if possible.