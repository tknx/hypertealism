---
title: "Fencing Cords are poorly made... why?"
craft_id: 0C1144D5-A14D-44CE-BE5A-5983194F8425
craft_render: 2
date: 2026-12-04T21:19:36.189Z
lastmod: 2026-12-04T22:46:54.502Z
craft_published: 2026-12-04T21:40:08.631+00:00
---

So the standard fencing cord is PVC-wrapped 3P zip wire. It is routed to the pins of the 3-pin terminal block, then one side is split off to a clip which is usually soldered on like absolute crap and you are lucky to get strain relief, the other two cords going to the 2-prong. A bit of heat shrink at where the wire is peeled off maybe...

The poor quality of most of them has people buying Negrini cords at $70 a pop. And guess what. The soldering is even shittier than the cheap $10 cord. But the jacket is maybe silicone or some sort of rubber, so it is way more flexy, which is a real win.

Leon Paul makes a flexy clear jacket, but the wire gauge seems a bit thin, the strain relief crimps are poorly done and could benefit from some additional support. And the soldering is... well, messy is putting it kindly.

For $70 a cord, here is what we should actually expect:

- **Wire:** 22 AWG silver-plated copper alloy in a 44–46 AWG ultra-fine rope-lay stranding (think robotic torsion cable). FIE allows up to 1.0 Ω per conductor and 22 AWG is well under the limit, so going heavier just adds bulk and stiffness. Silver-plated alloy won't work-harden or turn green from sweat, and it's cabled around a central **aramid** (Kevlar/Twaron) strength core.
- **Geometry & Sheath:** Ditch 3P zip wire completely—flat ribbon fatigues on edge bends, and the peeled Y-split leaves the clip wire running bare in its thin inner insulation right where the abuse is. For foil and sabre, kill the split entirely: **two separate, fully jacketed cables come straight out of the 3-pin plug**. The main run is a **round, helically twisted 2-core cable** (pins B and C to the 2-prong) at roughly 2.8–3.2 mm OD, slimmer than flat zip and gliding cleanly inside a damp sleeve. The clip lead is its own **1-core cable** (pin A to the alligator clip), at least the FIE-mandated 40 cm. Both use thin-wall **FEP or PTFE** core insulation so the strands slide effortlessly, wrapped in a **tube-extruded, matte, halogen-free ether-based PUR/TPU** jacket (ester-based PUR turns sticky in sweat). PUR from plug to clip, no exposed inner insulation anywhere, no mid-cable boot to snag. Épée doesn't split at all, so it gets a round 3-core cable of the same build from 3-pin to 3-pin.
- **Plugs & Prongs:** Standard fencing plugs are a weak link—set-screws shear ultra-fine strands, and cheap split-leaf brass pins lose tension. Give us **gold-over-nickel plated beryllium-copper caged-spring pins** (Stäubli Multilam style) terminated with **crimped ferrules or machined crimp contacts**. Put them in a **modular, screw-together clear polycarbonate shell** (to keep FIE transparency rules happy). On foil and sabre the 3-pin shell has **two cable entries, each with its own collet and tapered bend-relief boot**, so the main cable and the clip lead never fight each other. If someone stomps on a plug in year twelve, you just swap the shell. If the clip lead gets mangled, you unscrew the shell and swap just that lead in a couple of minutes without touching the main cable.
- **Alligator Clip:** A plated steel or beryllium-copper clip with a **tight riveted pivot** and hardened, sharp teeth that actually bite the lamé. Current running through the spring doesn't matter (scoring boxes run milliamps), but current crossing a loose or corroded pivot does: that's how you get off-target white lights on valid hits. So the wire goes to the **jaw that bites the lamé**, never the other half. Never solder directly to 44 AWG wire—solder wicks up the strands and creates a rigid snap point. Instead, put a **gas-tight hex crimp** on a heavy-wall ring terminal (zero solder in the barrel), then **rivet the flat tongue to the biting jaw and solder over the rivet**. The rivet carries the load and the contact, the solder keeps the FIE happy and seals the joint. No heat shrink over the solder joint—FIE rules ban covering it—so you put a tapered silicone/TPU flex relief *behind* the crimp. Weapons control sees a bare, compliant solder joint, and the fine strands never touch solder.
- **Pull Protection:** Every cable, including the clip lead, has its own aramid core. At each end—inside the plug housing (a separate anchor for each cable) and at a dedicated tail lug on the clip—the aramid is tied off to bear 100% of the pull tension, with a tiny slack loop on the conductor so the copper never sees a yank.
- **Proof:** Every cord ships with a serial number and a test card: measured resistance of each conductor end-to-end, a continuity check while the cord is flexed and twisted, and a proof pull on the aramid at each end. Color-coded cores (A, B, C) so anyone at an armory table knows which is which without a meter. And publish the flex-cycle rating, like industrial robot cable does, instead of just saying it's tough.

This is a wire built to outlast the fencer.

P.S. Everything written here applies to mask cords too: a single-core cable of the same build, just in a white PUR jacket since FIE requires mask wires to be white or clear.
