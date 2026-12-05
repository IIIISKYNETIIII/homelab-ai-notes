# Ideas about mind and consciousness, 2,500 years, mapped to engineering

**Read this first.** Compiled by an AI assistant from about 34 web searches on 2026-12-05. Sources are mostly encyclopedias, blogs, press releases and preprints; **no primary text was read and nothing here was independently verified**. Items marked **[AI link]** are our own mapping, not established fact. We publish it as a starting map and would love corrections.

## 1. History in short
**Antiquity.** Plato: immaterial, immortal soul with three parts. Aristotle (*De Anima*): the soul is the *form* (functional organisation) of a living body, three levels (vegetative, sensitive, rational), an ancestor of functionalism. Epicureans: corporeal soul of atoms. Stoics: material "pneuma". Buddhism (Abhidharma): no fixed self, five aggregates; Yogacara "store consciousness" as a continuous stream keeping seeds. India: Advaita (consciousness alone is real), Samkhya (consciousness vs matter dualism), Nyaya, Jainism. China: *xin*, heart-mind, no sharp dualism; Wang Yangming: knowing and acting are one. Islam: Avicenna's "flying man" (suspended without sensation he would still know he exists), Mulla Sadra (identity as continuity of a whole), al-Ghazali. Middle Ages: Augustine (introspection), Aquinas (soul as form of the body).

**Classical age.** Descartes (two substances; objections from Hobbes and Elisabeth of Bohemia). Spinoza (mind is an idea, double aspect). Leibniz: unconscious "small perceptions" and the **mill argument**: enlarge a thinking machine and you only see parts pushing each other, nothing that explains perception. Hume: mind as a bundle of perceptions. Kant: transcendental unity of apperception. Precursors of computing: Llull's combinatorial art, Leibniz's calculating machine, Lovelace (1843: the machine originates nothing), answered by Turing (1950: you can instruct it to be original).

**19th century.** Helmholtz: unconscious inference in perception (ancestor of predictive brains). Fechner (psychophysics), Wundt (introspection), Brentano (intentionality), William James (stream of consciousness), Husserl (retention and protention).

**Early 20th century.** Freud (conscious / preconscious / unconscious), Bergson (memory differs in kind from perception), Peirce, neutral monism (Russell, Mach, James), Whitehead's process view, behaviourism, Gestalt, the cognitive revolution.

**1940-1980.** McCulloch-Pitts neuron (1943), Hebb (1949), Wiener's cybernetics (1948), Turing (1950), Dartmouth (1956). **Ashby**: homeostat; the law of requisite variety (a regulator needs at least the variety of the disturbances); Conant-Ashby (a good regulator must model the system). Philosophy: identity theory, functionalism (Putnam), Block's access vs phenomenal consciousness, Nagel's bat, Searle's Chinese room, Jackson's Mary. Neuroscience: Penfield, Sperry's split brain, Libet, Jaynes (controversial).

**1980-2000.** Edelman's neural Darwinism, Crick & Koch and the search for neural correlates, Minsky's Society of Mind (1986), Dennett's multiple drafts (1991), Varela-Thompson-Rosch enactivism, Maturana-Varela autopoiesis, Chalmers's "hard problem" (1995).

## 2. Today's catalogue (evidence state, and what it suggests for an engineered system)
Context: a web map lists 222 theories; the ConTraSt database tracks only four (GNW, RPT, IIT, HOT) across 511 experiments.

| Theory | Idea | Evidence (as summarised) | Engineering reading [AI link] |
| --- | --- | --- | --- |
| Global workspace (Baars, Dehaene) | competing specialists, a small space broadcasts the winner | an adversarial 2025 study (Cogitate) contradicted key predictions without a winner; AI implementations exist (shared band-limited channel, routing for sequential reasoning) | specialists + a narrow shared channel |
| LIDA (Franklin) | coalitions compete for the workspace, winner broadcast to memory and action | no scores found | ready wiring plan |
| Conscious Turing Machine (Blum & Blum) | formal model: long-term memory, small stage, broadcast, limited resources | no independent replication found | explicit resource limits |
| Integrated information (Tononi) | consciousness = causal integration, hardware dependent | contradicted in part by Cogitate | says classical CPU programs lack it: cite honestly |
| Recurrent processing (Lamme) | feedback loops in sensory cortex | 140 experiments, challenged | testable: does an output-to-input loop improve results? |
| Higher-order / reality monitoring | a thought about one's own thought | few experiments | calibration: can it say what it does not know? |
| Predictive brain / active inference (Friston, Seth) | predict, correct error, act to reduce surprise | not itself a theory of consciousness; criticised as unfalsifiable | predict -> compare -> correct loop; internal objectives |
| Attention schema (Graziano) | a model of one's own attention helps control it | 3 small agent studies show gains | cheap candidate: each module holds a small model of what is attended |
| Thousand Brains (Hawkins; Monty) | columns learn reference frames and vote | white paper 2024, early stage | close to specialist voting, but see our result below |
| Complementary learning systems | fast hippocampal + slow cortical memory, replay in sleep | several models (C-HORSE etc.) | write fast while awake, consolidate at night |
| Neural Darwinism, evolution | selection among neuronal groups | old, not retested here | fits replicators |
| Autopoiesis, enactivism | mind needs a self-maintaining embodied being | 2026 preprint: vulnerability may favour openness | resources to maintain, thermal brakes as a form of vulnerability |
| Biological naturalism (Searle, Seth 2025) | consciousness tied to life, not computation alone | ~50 peer commentaries, open | even a perfect program may feel nothing |
| Dendritic integration (Larkum, Aru) | consciousness in pyramidal-neuron dendrites coupled with thalamus | experimental base, 2025 preprint unverified | node with two inputs (context / content) |
| CEMI, Orch-OR | EM field / quantum microtubules | author-led, no independent replication | set aside for engineering |
| Perceptronium (Tegmark) | information, integration, independence, dynamics | formal hypothesis | four-point grid to measure architectures |
| Integrated world model (Safron) | coherent generative world model for an embodied agent | mostly the author's papers | a visible model of the owner's world |
| Strange loop (Hofstadter), transparent self-model (Metzinger) | the "I" is a self-referential pattern / process | philosophy | identity as a process that describes itself, not a frozen file |
| Society of Mind (Minsky) | a mind is a society of mindless agents; hard part is joining them | design idea | tiny specialists: the joining matters, not the count |
| Multiple drafts (Dennett), illusionism (Frankish) | no central theatre | critics: confuses experience with behaviour | competition of coalitions |

**Mind-copy and identity:** Parfit (identity reduces to degrees of psychological continuity); gradual neuron replacement preserves identity if continuity is preserved; non-reductive views demand an extra fact. No consensus.
**Context figures (as reported):** fly connectome ~139,000 neurons (FlyWire 2024); a company claims 91-95 % correct behaviours for an emulated fly (03/2026); ~166,700 neurons on one FPGA (preprint); 1 mm3 of mouse cortex (~100,000 neurons, MICrONS); speech BCI: 125,000-word vocabulary with 23.8 % error (ALS patient, >3,800 h).

## 3. Threads we draw (all [AI link], to be argued with)
1. The soul as form/function (Aristotle) -> functionalism: what counts is organisation.
2. The unconscious precedes the conscious (Leibniz, Helmholtz, Fechner, Freud, Bergson) -> predictive brain, night-time consolidation.
3. No fixed self (Hume, Buddhism, Sadra, James, Metzinger, Hofstadter, Parfit) -> an AI's identity should be a **process that describes itself**, not a frozen file.
4. Modules (Plato, Aristotle, aggregates, Kant, Minsky) -> specialists; the constant difficulty is **joining** them.
5. Requisite variety (Ashby): our voting champions are highly correlated, so voting could not help (measured, see the architecture note).
6. Good regulator (Conant-Ashby): to regulate a fleet, carry a model of it, which is what a visualised "city" tries to be.
7. Lovelace's objection ("it originates nothing") and Turing's reply: test on unseen problems with a memory that grows.
8. Leibniz's mill, Nagel, Jackson, Chalmers say the same across 300 years: looking inside does not show experience. Passing every test would **not** let us infer experience from the machinery.
9. Life and embodiment (Aristotle, Merleau-Ponty, Varela, Seth, Damasio): consciousness may need a being that maintains itself.

## 4. Honest gaps
Little on Merleau-Ponty, Peirce, Spinoza in depth, al-Ghazali (positive teaching), Shinto, African and Native American traditions, oral traditions, Neoplatonism and Gnosticism. No primary text read.
