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
   |BR| [[61|404]]

   When an embedded-systems architect is responsible for (software) architecture, it should be clear *what
   ‘architecture’ is* --- but **it isn't**! It may even depend on your geopolitical background and whether you're
   schooled in the ‘V-model’.
   |BR|
   The confusion is basically: What is the order of ‘design’ versus ‘architecture’?
   |BR| [[52|346]]

   When an embedded-systems architect is responsible for (software) architecture, it should be clear *what
   ‘architecture’ is* --- but **it isn't**! There are many interpretations, and it may even depend on your geopolitical
   background and whether you're schooled in the ‘V-model’. 
   |BR|
   The confusion is basically: What is the order of ‘design’ versus ‘architecture’?
   |BR| [[56|378]]


   When someone is trained in one system, and somebody else in another, effective collaboration is hard. So, again, it's
   time to clear the fog. Let’s study the layers to reconcile the differences.  As an architect, I feel responsible for
   deciphering.

The classic (German) ‘V-Modell’ ---with a background in systems engineering--- has 3 layers; from bottom to top:
Implementation, Design and Architecture. Several derivations exist, like a business layer on top and the software
V-model.  With a test aspect for every layer,  it’s a big improvement over the older (US) “Waterfall” model.
|BR|
The model is clear: the architecture layer comes above the design layer!

But we can also argue for inversion of the layers, placing “design” above “architecture”.
|BR|
In the web world, or more generally when the look & feel are valuable for the business, the term ‘design’ often refers
to things like ‘UX/UI design’. ‘Architecture’ is then seen as a technical detail.  This kind of “design” is more
conceptual. Then ‘design’ is used as in, “admiring the *design* of a supercar”.
|BR|
Usually, that car is then crafted with the V-model, which puts architecture above design again --- I warned you, it’s
complicated...

The authority-bearing Uncle Bob (Martin) combines the two layers. He argues that (software) “architecture” and “design”
are basically the same.  However, he makes an important remark. He says there are high-level and low-level
decisions, but they form a continuum --- not two separate phases.

Here, I see the influence of different schools. The (software-only, US) waterfall model represents a time ordering,
whereas the (European, Systems) V-model explicitly states that the model has **no** time/order.  When schooled
in waterfall, you think in phases too. With waterfall, “higher” implies “earlier”. But for a systems architect
trained in the V-model, “higher” only means “more abstract” ---and possibly more important.
|BR|
Finally, when you embrace Lean, Agile, or Scrum, those phases are old-school. Nowadays “earlier” is mostly
driven by business importance.

It’s important to recognise those differences. When you work in a European-based embedded-systems industry and discuss
‘architecture’ with a US-based architect working on a web application, the risk of being misaligned is high.
|BR|
Still, an architect should be able to bridge that gap.

Remember, it doesn't matter which school you belong to: a genuine architect should lead and give teams a clear path. One
that efficiently leads from business needs to technical solutions. It involves making high-level decisions; sometimes
you shine with technical skills. And at times, fog-fighting is your job!


------------------


#CodeXorArchitect --- Your #TechFluencer


..  LocalWords:  TechFluencer V-Modell Modell supercar

