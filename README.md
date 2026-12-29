# Hi, I’m Aminreza.

I build learning algorithms from scratch in Python. These two experiments let you change an input and trace the result in your browser.

<table>
<tr>
<td width="57%"><a href="https://aminreza3303.github.io/graph-by-hand/"><img src="graph.png" alt="Two fixed labels spread through a network of fourteen nodes" width="440"></a></td>
<td align="center"><a href="https://aminreza3303.github.io/grad-by-hand/"><img src="xor.png" alt="XOR classifier separating opposite corners after 75 updates" width="258"></a></td>
</tr>
<tr>
<td valign="top">

**[Graph by Hand](https://github.com/aminreza3303/graph-by-hand)**

How far can a label travel? Set H to −1 and watch label propagation flip the prediction at G, two edges away.

[Experiment with the graph](https://aminreza3303.github.io/graph-by-hand/)

</td>
<td valign="top">

**[Grad by Hand](https://github.com/aminreza3303/grad-by-hand)**

I wrote a small autodiff engine to train a network on XOR. Replay 200 updates, then try changing one weight.

[Change a weight](https://aminreza3303.github.io/grad-by-hand/)

</td>
</tr>
</table>

### Why did a locker bank with 14 empty doors reject a parcel?

[![Parcel P-201 fits in the original bank. The proposed bank has 14 empty doors, all too small.](p-201.png)](https://aminreza3303.github.io/parcel-replay/?parcel=P-201)

All four large doors were taken. I built **Parcel Replay** to see which deliveries a new layout would lose. On 80 held-out arrivals from a synthetic week, it accepted **75 instead of 61**. That gain hides three large parcels that lost their spot.

[Replay that delivery](https://aminreza3303.github.io/parcel-replay/?parcel=P-201) · [Read the model and run the tests](https://github.com/aminreza3303/parcel-replay#the-decision)

### Which agent skills can move between tools?

[Skill Lens](https://github.com/aminreza3303/skill-lens) compares 1,000 public skills across Claude Code, Codex and Antigravity. I traced setup signals to their source lines so a team can check dependencies before installing a skill.

[Filter by product stage](https://aminreza3303.github.io/skill-lens/) · [See a false positive](https://github.com/aminreza3303/skill-lens#what-changes-when-you-switch-hosts)

### Other decisions I’ve worked on

| Question | Tool |
| --- | --- |
| Will the cabinet fit the site? | [LockerLab](https://github.com/aminreza3303/io-box-sampler) turns a locker mix into dimensioned views and a bill of materials. |
| Which supplier can fill the order? | [Torob Business](https://github.com/aminreza3303/toro-bb) compares offers across a shopping list and shows why an item was excluded. |
| What can an agent learn from an unfamiliar dataset? | [OKF Updater](https://github.com/aminreza3303/okf-updater-agent) inspects schemas and generates a metadata manifest. |
