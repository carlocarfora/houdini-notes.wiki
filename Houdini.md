#### Contents

[Opinputpath Syntax](Houdini#opinputpath-syntax)  
[Import Fields into Dops](Houdini#import-fields-into-dops)  
[Explicit Cache](HHoudini#explicit-cache)  
[Velocity from particles](Houdini#velocity-from-particles)  
[Switch solver](Houdini#switch-solver)  
[Measure Area](Houdini#measure-area)  
[Group Polygon Islands](Houdini#group-polygon-islands)  
[Attribute Transfer Activate RBD](Houdini#attribute-transfer-activate-rbd)  
[Hrender](Houdini#hrender)  
[Shadow Matte with takes](Houdini#shadow-matte-with-takes)  
[Convert sim velocity to vdb](Houdini#convert-sim-velocity-to-vdb)  
[Sparks/Sparkler Setup](Houdini#sparkssparkler-setup)  
[Car on Fire Setup](Houdini#car-on-fire-setup)  
[Select connected prim from partial selection](Houdini#select-connected-prim-from-partial-selection)  
[Simple Vex Raytracer](Houdini#simple-vex-raytracer)  
[Pyro Vorticles and Turbulence Masking](Houdini#pyro-vorticles-and-turbulence-masking)  
[Houdini Car Rig](Houdini#houdini-car-rig)  
[Matcap Material](Houdini#matcap-material)  
[Dual Rest Blend in SOPs](Houdini#dual-rest-blend-in-sops)  
[Pyro Displacement](Houdini#pyro-render-time-displacement)  


#### Opinputpath Syntax 

This is the syntax for opinputpath, also just for note the Attribute VOP inputs start from 1 not 0 when being referenced!

    op:`opinputpath(".",1)`
  
#### Import Fields into Dops

To import a field from SOPS (in my case it was velocity) use a SOP vector field node and a field force node.

To ensure field is read in per-frame set default operation to Set Always.

[[images/import_fields.png]]

#### Explicit Cache

To resume simulations from midway or through crashes, turn on "Save Checkpoints" in the DOP Network node. Set "Checkpoint File" to a temporary location and set "Checkpoint Trail Length" to a reasonable value i.e 5 frames.

[[images/checkpoint_save.jpg]]

#### Velocity from particles

This came up on ODForce, luckily the project I just worked on did just that so I put together a hip file to show how. 

Basically uses VDB from Particles set to velocity trail to create a new field and we pull the velocity data from the input particles. We name our new field vel so it gets picked up when we source it into DOPS.

[velocity_from_particles.zip](files/velocity_from_particles.zip)

#### Switch solver

[[images/switch_solver.gif]]

Trying to understand how the switch solver worked, I came up against a few problems and couldn't quite figure out the help file scene.

In the end thanks to some help from [SideFX](https://www.sidefx.com/index.php?option=com_forum&Itemid=172&page=viewtopic&p=189389) forums I was able to come up with a nicely working test scene.

The key thing is to make sure the cloth solver is activated on the first frame, otherwise you get the error:

`Error: /obj/AutoDopNetwork/car/emptyobject1: required integer point attribute "initialpid" is missing.`
  
Switching back to an RBD object from the cloth, you have to ensure that you recalculate the centre of mass with an RBD State node. I still got some funky behaviour after but tweaking the physical parameters of the ground plane and "car" seemed to sort that out. 

[switch_solver.zip](files/switch_solver.zip)

#### Measure Area

Came up on the ODForce forums, put together a quick scene to show how you measure area for a bunch of primitives, promote to detail via sum, then back to the primitives so they all have the relevant total area!

[measure_area.zip](files/measure_area.zip)

#### Group Polygon Islands

Another ODForce question, this one uses the Partition SOP along with connectivity to make groups for primitive islands.

[group_polygon_islands.zip](files/group_polygon_islands.zip)

#### Attribute Transfer Activate RBD

Activating RBD packed objects using a colour and attribute transfer.

[[images/attribute_transfer_active.gif]]

[attribute_transfer_active.zip](files/attribute_transfer_active.zip)

#### Hrender

Quick reference to copy paste the settings for a frame range using hrender:

    hrender -v -e -f FRAME_START FRAME_FINISH -d OUT_NODE FILENAME

#### Shadow Matte with takes

Someone on [odforce](http://forums.odforce.net/topic/27235-shadow-catcher-to-match-live-action/) wanted to know how to use the shadow matte material with takes. This is a very quick and basic setup to demonstrate.

[shadow_matte_take.zip](files/shadow_matte_take.zip)

#### Convert sim velocity to vdb

When converting houdini volume velocity to vdb it won't work if they aren't the same dimensions. Default velocity sampling is set to Faces, in the smoke/pyro object change Initial Data/Velocity Sampling to Center and you should get the same dimensions for all 3 vel components.

[source](http://forums.odforce.net/topic/18896-convert-sim-velocity-into-vdb-vector-field/?do=findComment&comment=114143)

#### Sparks/Sparkler Setup

Hip file for a simple spark/sparkler set up, example video on vimeo.

[CC_sparks.hiplc](files/CC_sparks.hiplc)

#### Car on Fire Setup

Hip file for the car on fire scene, example video on vimeo. File is a little large at 29MB as it has a locked node for the car model.

[Car on fire on Vimeo](https://vimeo.com/226452896)  
[CC_car_on_fire.hiplc](files/CC_car_on_fire.hiplc)

#### Select connected prim from partial selection

Nice way to select a whole primitive from a partial selection. It can be a partial selection from points, 
prims, edges, and even using colour to promote selections.

[[images/selectExpand.gif]]

[CC_expandSelect.hip](files/CC_expandSelect.hip)

#### Simple Vex Raytracer

This is a simple VEX raytracer that I put together for learning purposes. It starts from simple intersections 
and ends with a simple image that has shadows, diffuse shading, anti-aliasing, phong + blinn highlights, an area light, a sphere with basic reflection and depth of field.

A few sources to credit for help, [this](https://tmdag.com/vopraytracer-pt1/) tutorial was the start and I ported most of it over from VOPS to VEX. [This](https://vimeo.com/228370204) video was very helpful in implementing an area light, and [this](https://www.scratchapixel.com/lessons/3d-basic-rendering/introduction-to-shading/reflection-refraction-fresnel) website helped understand the basics of implementing reflection. For 
the depth of field implementation [this](http://cg.skeelogy.com/depth-of-field-using-raytracing/) website 
had a great explanation.

Watch the video to see it in action.

[Simple Vex Raytracing on Vimeo](https://vimeo.com/256054658)  
[CC_raytrace.hip](files/CC_rayTrace.hip)

#### Pyro Vorticles and Turbulence Masking

An example scene showing two different ways of adding detail to a pyro sim using vorticles and turbulence masking. The detail is targeted at high pressure areas.

[[images/pyro_turbulence.gif]]  
[CC_pyroTurbulence.hip](files/CC_pyroTurbulence.hip)

#### Houdini Car Rig

I have had some interest for a while about a scene file or HDA for the car rig I posted up on Vimeo. While unfortunately it was built in a non-commercial edition 
of Houdini, I decided to clean it up a bit and release it for download.

[Houdini Car Rig](https://vimeo.com/150671384)  

[CC_houdiniCarRig.zip](files/CC_houdiniCarRig.zip)

#### Matcap Material

Here's a simple example of a matcap material for Mantra.

[[images/matcapExample.jpg]]  
[CC_matcap.hip](files/CC_matcap.hip)

#### Dual Rest Blend in SOPs

Simple setup for doing a dual rest blend in SOPs. I find this simple/quick to do and lets me cache out my volume with just the blended rest fields.

[[images/restfields.gif]]  
[CC_restFields.hip](files/CC_restFields.hip)

#### Pyro Render Time Displacement

Setup for displacing pyro sims at render time for extra detail. I've gone extreme with these examples to illustrate the point, subtle usage to get extra detail I find works best. I've also used the dual rest blend setup in this.

[[images/pyroDisplacement.gif]]  
[CC_pyroDisplacement.hip](files/CC_pyroDisplacement.hip)
