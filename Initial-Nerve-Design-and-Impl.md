## The Nerve
At a high level this diagram shows the basic components involved in a basic nerve from a synapse to stimulate it to the synapse that stimulates the next nerve. Each of these components are simulated in the code and described in some detail here.
![The Nerve](https://github.com/HarmSluiman/NNN/blob/master/design/overview/nnnNerve.png)

### Design commentary on how each component relates to the other
* **Synapse:**

A synapse is instantiated from a Bouton when there is energy potential and an available Dendrite to transfer to. Once a synapse is in place it is permanent. An available Dendrite is defined by being without and existing synapse and in a location only one increment away.
* **Dendrite:**

Dendrites begin at a root point on the Nerve cell and over time are attracted by Boutons in the near physical area. The longer a Bouton has attraction potential the Dendrite will "grow" toward it. If it is next to a high potential Bouton a Synapse is created. A Dendrite can only have one synapse in a given location, however a location with a dendrite and no synapse can grow and eventually connect with a synapse. This means that as a dendrite grows, each location it comes to occupy can either continue to grow or become connected with a Synapse.
* **Nerve Cell:**

A Nerve cell is the nexus of energy being transmitted through the overall structure. Through the collection of Dendrites rooted on it signals are collected, accumulated and then passed through the Axon. A Nerve takes time to absorb the input and develop the energy potential to propagate the signal through the Axon.
* **Axon:**

An Axon's basic purpose is to carry a signal accumulated in a Nerve cell to a set of terminals for propagated stimulation if possible. An Axon has a physical length which introduce delays in propagation as well as some signal loss. In this implementation an Axon does not occupy space by consuming a location. It can be considered to exist in a 4th dimension thus simplifying the physical routing limitations that could occur. In this implementation an Axon will simply introduce delay.
* **Terminal:**

Terminals are rooted in an Axon and do not expand far, but under prolonged high energy potential will grow. A Terminal acts only as a conduit for energy to pass to a Bouton. Similar to a Dendrite a Terminal can grow, but it's direction of growth is simply away into open space and away from other energy. This is based on the basic concept that any given charge repels similarly charge particles. If a terminal remains under high potential pressure it will grow away into more locations. This potential threshold seems higher than dendrite growth and thus Terminals grow more slowly.
* **Bouton:**

Boutons are the objective of a Terminals potential. They manage the distribution through a Synapse, as well as the attraction of Dendrites and if holding a high enough potential, they trigger the growth of a terminal and additional Boutons. If a bouton is stimulated enough it with establish a Synapse to a Dendrite as noted above.
* **Location:**

Locations are used to simulate existence in a three dimensional space. They can only be occupied by one entity. A dendrite or a Terminal. While in the real world an Axon should also occupy space as well as the various boundary spaces between entities the enable chemical flow as well other material needed to sustain this entire system, in this simulation model, the effects of those supporting systems are simulated rather than the system itself. This allows for a computational efficiency since the impact of physical space can be calculated rather that consuming volatile memory.

### An approach to time
Time is involved in three aspects of this model. It is implemented independently in each nerve, but with a common characteristic. Each factor is implemented with an continuous looping thread as long as the nerve is alive, either simply providing a delay or implementing a time based impact on intervals.
* Decay

A Nerve flushes all potential once it pushes a signal int an Axon. On a cycle of "boutonDecayCycle" a Bouton will propagate if possible and decay by 100% - "boutonDecayFactor".

* Regeneration

A Synapse takes time to regenerate before it can fire again. This is reflected by the cycle time a Bouton waits between propagation/ and attraction attempts.

* Trigger and Propagation

Once a Energy passes across a Synapse to a dendrite a series of chemical reactions take place based on availability of particular ionized elements and their admission into the dendrite and on to the Nerve. At any point in time signals can arrive to the nerve from various Synapse via the Dendrites and be blended into the same reaction process that eventually builds enough potential to propagate a signal through the Axon. Once propagated the chemical environment will decay until charged again.

The Nerve implementation of this effect waits a number of milliseconds based on "nervePropagationDelay", and then accumulate the current potentials and pushes it down the Axon, and reset the potential to 0.

Once the signal arrives at the terminal end of the Axon is it equally distributed to all the current terminals, which each have a Bouton.

Each Bouton holds the potential until passed a Synapse or decays. The signal fires to a Synapse once it is higher than "boutonMinimumPropagation". Once fired the Synapse can only propagate up to "boutonPropagateAmount". 

On a cycle of "boutonDecayCycle" if the potential in a Bouton is greater than "boutonDendriteAttractionThreshold" nearby Dendrites will either connect via a Synapse or be stimulated to grow 1 space unit closer. This cycle also represent the regeneration of a Synapse.

Once a Bouton has fully decayed or propagate, it will pause for "boutonRefreshCycle". 