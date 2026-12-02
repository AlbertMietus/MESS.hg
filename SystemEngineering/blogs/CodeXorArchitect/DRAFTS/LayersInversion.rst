.. Copyright (C) ALbert Mietus, 2026

.. image:: images/LayersInversion.png
   :width: 100%


.. _layers-inversion:

Layers Inversion
================

.. post::
   :tags: CodeXorArchitect
   :category: LinkedIn-Post

   :reading-time:	ToDo
   :LinkedIn: 		ToDo

   When an embedded-systems architect is responsible for the (software) architecture, it should be clear *what
   ‘architecture’ is* --- but **it isn't**! Not only does every company have its own interpretation, but it also depends
   on your geopolitical background and whether you're schooled in the ‘V-model’.
   |BR|
   The confusion is basically: What is the order of ‘design’ versus ‘architecture’?

   When someone is trained in one system, and somebody else in another, effective collaboration is hard. So, again, it's
   time to clear the fog. It isn’t about the best; it's about teamwork. As an architect, I feel responsible for
   deciphering.

The classic (German) ‘V-Modell’ ---with a background in systems engineering--- has 3 layers; from bottom to top:
Implementation, Design and Architecture. Sometimes an extra “business” layer is added on top. Several derivations exist,
like the software V-model. Notice that the key of the V-model(s) is the upward-bent “Integration-and-Test” aspect ---
not the layers. That is a big improvement from the older (US) “Waterfall” model.
|BR|
In short, “architecture” comes above “design” in the V-model.

But again, that is just one possibility. We can also argue for another route, one that places “design” above
“architecture”. For example, in the web world, or more generally for software where the look & feel are valuable for the
business, the term ‘design’ often refers to things like ‘UX/UI design’. Software architecture is seen as a technical
detail to implement that.
|BR|
This kind of “design” is more conceptual. Then ‘design’ is used as in, “admiring the *design* of a supercar”.
|BR|
Usually, that car is then crafted with the V-model, which puts architecture above design again --- I warned you, it’s
complicated ...

The authority-bearing Uncle Bob (Martin) even combines the two layers. He argues that (software) “architecture” and
“design” are basically the same.  However, he makes a small but important remark. He says there are high-level and
low-level decisions, but they form a continuum --- not two separate phases.

Here, I see the influence of different schools. The (software-only, US) waterfall model represents a time ordering,
whereas the (European, Systems) V-model explicitly states that the (V-) model has **no** time/order.  When you are
schooled in waterfall, you think in phases too. With waterfall, “higher” implies “earlier” too. Unlike for a systems
architect trained in the V-model, where “higher” only implies “more abstract” and possibly more important.
|BR|
Finally, when you embrace Lean, Agile, and possibly Scrum, those old big phases are old-school. Nowadays “earlier” is
mostly driven by business importance.


It’s important to recognise those differences. When you work in an EU-based embedded-systems industry and discuss
‘architecture’ with a US-based architect working on a web application, there is a high risk of not being aligned. You’re
simply not playing in the same league; it will never be a fair playing field.
|BR|
Still, an architect should be able to bridge that gap.

Remember, it doesn't matter which school you belong to; a genuine architect should lead and give your teams a clear
path. That effectively leads from business needs to technical solutions. Usually, it involves big, high-level, important
decisions; it's fun when you can share your technical skills, and sometimes you simply have to remove some fog.


------------------


#CodeXorArchitect --- Your #TechFluencer


..  LocalWords:  TechFluencer V-Modell Modell supercar

