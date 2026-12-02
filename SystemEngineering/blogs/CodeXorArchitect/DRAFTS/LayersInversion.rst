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
In short, “architecture” comes above “design” in the V-model. Even when you’re using a lean/agile approach,
architecture is more abstract than design.

But again, that is just one possibility. We can argue another route also, that places “design” above “architecture”.
For example, in the web world, or more generally for software where the look & feel are valuable for the business, the
term design often refers to things like ‘UX/UI design’. Software architecture is seen as a technical detail to
implement that.
|BR|
This kind of “design” ---often represented by drawings or pictures--- is more conceptual.  Then the term ‘design’ is
used as in, “admiring the *design* of a supercar”!
|BR|
BTW, usually that car is then crafted with the V-model, which puts architecture above design again --- I warned you, it’s
complicated ...

After arguing which of the two layers comes on top, we have only one alternative left. And indeed, some claim that
“architecture” and “design” are basically the same! Like the authority-bearing “Uncle Bob” (Martin) does.
|BR|
However, he makes a small but important remark about that.  He says there are high-level and low-level decisions, but
they form a continuum --- not two separate phases.

Here, I see the influence of different schools. The (Software-only, US) waterfall model represents a time ordering,
whereas the (European, Systems) V-model explicitly states that the (V) model has **no** time/order.  When you are
schooled in waterfall, you think in phases too. With waterfall, “higher” implies “earlier” too. Unlike for a systems
architect trained in the V-model, where “higher” only implies “more abstract”, and possibly more important.
|BR|
Finally, when you embrace a Lean, Agile, possibly Scrum, process, those old big phases are old school. Then “earlier”
only means more important for the business; in every variant of both models. That makes any debate on the best term
definition useless.



XXXX






#CodeXorArchitect --- Your #TechFluencer

---

Words:
 * LEAD 60-110
 * TOTAL: 250
 - ca 3 paragraph (250-80)/3 ==> 60 each

Zie `~/work/MIJN.docs/MoreBlogs/0.meta/2.CodeXorArchitect.rst` (etc) voor info.

* Plaatje voor linkedIn maken met `~/work/MIJN.docs/tools/AddText-toHeaderImage.html`
* Basis: ~/work/MESS,hg/SystemEngineering/blogs/CodeXorArchitect/images/base/CodeXorArchitect-header-1128x368.png
* The kop/title (met spaces) er overheen. #CodeXorArchitect als reeks

..  LocalWords:  TechFluencer V-Modell Modell supercar
