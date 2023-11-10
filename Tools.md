# Tool selection

There are many types of tools for CNC milling. Each tool type will be adequate for a specific type of operation which in turn corresponds to a specfic feature of a geometry. Therefore it is common practice to use multiple tools within a single job to mill a single geometry. Usually CNC machines come with an automatic tool-changer. Assigning tools to individual operations is done inside Fusion360 when creating a [rake angle](https://github.com/BmadeRobots/Process_Timber-Milling/wiki/3.-CAM#selecting-a-tool).

Cutting tool selection will be predicated on the basis of understanding the foregoing properties that are already pre-determined, the expectations of anticipated feed speeds to be achieved (capacity), and cost-efficiency. These all contribute to making the decision of what tooling is most suitable and cost-effective for the job.

# Types of cutting mills

<img src="https://github.com/BmadeRobots/Process_Timber-Milling/blob/main/wiki_images/Screenshot%202023-11-10%20165017.png" align="center" width="600">

<br>
<br>
<details>
<br>
<summary><h2>End mill</h2></summary>

<br>
<br>
<details>
<br>
<summary>Flat end mill</h2></summary>
</details>

<br>
<br>
<details>
<br>
<summary>Ball nose end mill</h2></summary>
</details>

<br>
<br>
<details>
<br>
<summary>T-slot end mill</h2></summary>
</details>

An end mill is a type of [milling cutter](https://en.wikipedia.org/wiki/Milling_cutter), a [cutting tool](https://en.wikipedia.org/wiki/Cutting) used in industrial [milling](https://en.wikipedia.org/wiki/Milling_machine) applications. It is distinguished from the [drill bit](https://en.wikipedia.org/wiki/Drill_bit) in its application, geometry, and manufacture. While a drill bit can only cut in the axial direction, most milling bits can cut in the radial direction. Not all mills can cut axially; those designed to cut axially are known as end mills.

End mills are used in milling applications such as profile milling, tracer milling, face milling, and plunging.

### Features of an end mill

<img src="https://github.com/BmadeRobots/Timber-machining/blob/main/wiki_images/End-Mill-Anatomy-768x1024.jpg" align="left" width="300">

Milling cutters come in several shapes and many sizes. There is also a choice of coatings, as well as [rake angle](https://en.wikipedia.org/wiki/Rake_angle) and number of cutting surfaces.

* **Type:** Several standard types of milling cutters are used in industry today, which are explained in more detail below. Each types of tool is suited for a specific type of feature.

* **Diameter:** Similar to the type or geometry of your tool, the diameter your selected tool will directly affect your geometry. A tool with an appropriate diameter should be chosen in order to access the features with the specific dimentions. 

* **Flutes / teeth:** The flutes of the milling bit are the deep helical grooves running up the cutter, while the sharp blade along the edge of the flute is known as the tooth. The tooth cuts the material, and chips of this material are pulled up the flute by the rotation of the cutter. There is almost always one tooth per flute, but some cutters have two teeth per flute.[[1]](https://en.wikipedia.org/wiki/Milling_cutter#cite_note-1) Often, the words flute and tooth are used interchangeably. Milling cutters may have from one to many teeth, with two, three and four being most common. Typically, the more teeth a cutter has, the more rapidly it can remove material. So, a 4-tooth cutter can remove material at twice the rate of a two-tooth cutter.

* **Helix angle:** The flutes of a milling cutter are almost always helical. If the flutes were straight, the whole tooth would impact the material at once, causing vibration and reducing accuracy and surface quality. Setting the flutes at an angle allows the tooth to enter the material gradually, reducing vibration. Typically, finishing cutters have a higher rake angle (tighter helix) to give a better finish.

* **Center cutting:** If the tool is center-cutting or not will determine weather the tool can plunge straight into the material or not. Some milling cutters can drill straight down (plunge) through the material, while others cannot. This is because the teeth of some cutters do not go all the way to the centre of the end face. However, these cutters can cut downwards at an angle of 45 degrees or so.

* **Roughing or Finishing:** Different types of cutter are available for cutting away large amounts of material, leaving a poor surface finish (roughing), or removing a smaller amount of material, but leaving a good surface finish (finishing). A roughing cutter may have serrated teeth for breaking the chips of material into smaller pieces. These teeth leave a rough surface behind. A finishing cutter may have a large number (four or more) teeth for removing material carefully. However, the large number of flutes leaves little room for efficient [swarf](https://en.wikipedia.org/wiki/Swarf) removal, so they are less appropriate for removing large amounts of material.

* **Coatings:** The right tool coatings can have a great influence on the cutting process by increasing cutting speed and tool life, and improving the surface finish. [Polycrystalline diamond](https://en.wikipedia.org/wiki/Polycrystalline_diamond) (PCD) is an exceptionally hard coating used on cutters that must withstand high abrasive wear. A PCD coated tool may last up to 100 times longer than an uncoated tool. However, the coating cannot be used at temperatures above 600 degrees C, or on ferrous metals. Tools for machining aluminium are sometimes given a coating of [TiAlN](https://en.wikipedia.org/wiki/TiAlN). Aluminium is a relatively sticky metal, and can weld itself to the teeth of tools, causing them to appear blunt. However, it tends not to stick to TiAlN, allowing the tool to be used for much longer in aluminium.

* **Shank:** The shank is the cylindrical (non-fluted) part of the tool which is used to hold and locate it in the tool holder. A shank may be perfectly round, and held by friction, or it may have a Weldon Flat, where a [set screw](https://en.wikipedia.org/wiki/Set_screw), also known as a [grub screw](https://en.wikipedia.org/wiki/Grub_screw), makes contact for increased torque without the tool slipping. The diameter may be different from the diameter of the cutting part of the tool, so that it can be held by a standard tool holder.§ The length of the shank might also be available in different sizes, with relatively short shanks (about 1.5x diameter) called "stub", long (5x diameter), extra long (8x diameter) and extra extra long (12x diameter).

#### Flat end mill vs Ball nose end mill

Flat End Mills get their name from having a flat bottom all the way across, which then comes at 90 degrees onto our sides. Ball Nose Mills have a radius, a hemisphere, or half of a ball (which is where it gets its name from) to give it a rounded end instead.

So why would we use one of these types of tools over another? It really comes down to a combination of the type of geometry that we’re trying to machine and the stage of the process that we’re at.

If we look at our Flat End Mill, for example, when we cut away material using this, we’re going to be left with stock that has a flat bottom and straight-sided walls to match the tool’s geometry. This is perfect if the geometry that we’re trying to machine has a flat bottom and straight-sided walls. In this case, we can use a flat end mill to finish our parts to final form.

However, many parts have more complex, curved surfaces. For these, a Flat End Mill is not ideal to use. This is where we now move on to our Ball Nose mill. If we use this tool to cut through the material, again, we will be left with stock that has the geometry of the tool, i.e., the radius or the half ball on the end.

As you can see, when we have multiple passes using the Ball Nose Mill, we’re left with the material in between these, which are called cusps.
We can reduce the size of these cusps by reducing the size of the step over or the passes.

[![](https://github.com/BmadeRobots/Timber-machining/blob/main/wiki_images/introduction%20to%20milling%20tools.jfif)](https://www.youtube.com/watch?v=yU9QvIp5MwU&list=PLmA_xUT-8UlIgb8kWsg3L5OA2I9JxI1gc&index=2)

### Flute geometry

#### Downcutter vs Upcutter vs Compression

![](https://github.com/BmadeRobots/Process_Timber-Milling/blob/main/wiki_images/the-three-main-types-of-cuts-myhandtoolscom-191001_download.avif)

#### Number of flutes

Less flutes more adequate for timber, more flutes more adequate for metal
</details>
<br>
<details>
<br>
<summary><h2>Drills</h2></summary>

</details>

## Tool materials

Some common bit materials include the following:

* **High-speed steel (HSS):** This is [a tool steel bit](https://www.amazon.com/s?k=cnc+High-speed+steel+bits&tag=all3dp0c-20) with high heat resistance, wear resistance, and hardness. It’s much better than carbon steel when used for cutting tools and drill bits and is mainly recommended for cutting foams. HSS is processed from raw ore and is heated to its melting point before several elements and minerals are added to enhance the internal structure. HSS tool life is shorter compared to carbide.
* **Solid carbide (SC):** A sturdy and wear-resistant steel. [SC bits](https://www.amazon.com/s?k=cnc+Solid+carbide+bits&tag=all3dp0c-20) come in different types, ranging from cheap ones to high-quality ones that cost top dollar. When shopping for SC bits, you have to be extra watchful or you will end up with a knock-off. There are many forms of carbide (tungsten carbide, beryllium carbide, silicon carbide, etc.). Note that these bits can be brittle and should be handled with care.
* **Carbide-tipped:** Since carbide is costly, large-diameter CNC router bits have chunks of carbide brazed to a steel body. You then get the longevity of carbide with the lower cost of a steel core in [such bits](https://www.amazon.com/s?k=cnc+Carbide-tipped+bits&tag=all3dp0c-20).
Solid tungsten carbide bits: [Tungsten carbide bits](https://www.amazon.com/s?k=cnc+Tungsten+carbide+bits&tag=all3dp0c-20) are made using hard particles of tungsten carbide bound with metallic cobalt. These kinds of bits are super strong and durable, so they remain sharper for a much longer time than HSS bits.
* **Polycrystalline diamond (PCD) bits:** [These bits](https://www.amazon.com/s?k=cnc+Polycrystalline+diamond+bits&tag=all3dp0c-20) are made up of diamond particles sintered with a binder. The diamond is blended onto a carbide substrate to make an extremely hard and abrasive-resistant bit.


## Common tool failures

Tools usually fail for a couple of main reasons:

– They get too hot, which softens the tool and results in a dull edge. Tools have a certain maximum speed, called the “[Surface Speed](https://www.cnccookbook.com/what-is-sfm-plus-sfm-to-rpm/)” that governs how fast they can run against a given material. Running too slowly relative to feeds also generates a lot of heat due to Rubbing. This destroys a tool gradually, though gradual can mean a matter of minutes if the tool is hot enough.

– Tools can break because the flutes get too full, the chips have no place to go, and the tool jams and snaps off. This destroys a tool suddenly and is more commonly what beginners see.

– Excessive [Tool Deflection](https://www.cnccookbook.com/afraid-tool-deflection/) or Runout can lead to wear that will eventually break the tool.

A lot else can shorten a tools life–chipped edges in some materials, materials like stainless steel can “work harden” and suddenly become much harder during the cutting process, and some materials like aluminum try to weld themselves to the cutting edge if lubricant or appropriate tool coatings are not used. But, over heating and chip loading are the two main tool life enemies that are directly feeds and speeds related.