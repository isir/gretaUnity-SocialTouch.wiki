For information on the GRETA platform, you should refer to the main GRETA repository available on Github (https://github.com/isir/greta).

Unity (https://unity.com/) is a video game engine dedicated to 2D and 3D video game development. It features a physics engine, a user-friendly (as far as those things go) interface and a very active online community. This means that if you are unfamiliar with this software, there is plenty of tutorials and help available on internet. This documentation is not, however, a detailed step-by-step guide and instead assumes that you already have some idea of how both Unity and Greta work and how to develop for them. 

The aim of this documentation is to clarify how Unity and Greta communicate and can be used together to the extent permitted by each of those software, especially in the context of research on human-agent interaction. The code made available on Github is mostly the product of the GRETA team supervised by Catherine Pelachaud at ISIR, and for this specific GretaUnity repository, the example scenes were originally designed in the context of a project dedicated to studying social touch interactions between a human and a GRETA-controlled agent in virtual reality (VR). This mostly took the form of perception studies, which is why Section 3 further presents prototypical classes and flow which can be used to quickly setup a perceptive study in Unity, with or without a questionnaire.

Beware that GRETA was not originally intended to work with an engine such as Unity and there is therefore some friction in how they can work together. Depending on what you want to achieve, you may find that doing everything either in GRETA or in Unity directly could be significantly easier than trying to make them work together. That being said, they definitely can work together and I will now attempt to clarify the extent to which this is true, how and what you should be aware of to make your decision of using GRETA with Unity.

To summarize the most basic functionality of GRETA, it is, at its core, a software dedicated to the control of the animation of an artificial agent represented by a humanoid visual 3D model. GRETA’s strengths are that it allows to define and trigger expressive and communicative animations at a high semantic level. Its weaknesses are that it was intended to be used mostly for simulation purposes rather than direct interaction with a human, and although some development has been made to improve its interactive abilities, they remain sub-par for some purposes. This is where Unity comes into the picture, as video game engines are tailored to allowing players to interact with the games (environment or characters), either directly or through the use of an avatar. By combining GRETA’s and Unity’s strengths, the hope is to have a complementary framework that allows meaningful and dynamic communication/interaction between a human and an artificial agent.

GRETA is thus well suited to:
* Simulation of a humanoid social behavior based on high-level semantics gestures (e.g. psychological or social theories).
* Manual creation of expressive gestures and facial expressions to be re-used as is, semantically.
* Direct conversation between a human and an agent represented with a humanoid appearance showed on a computer screen.
* Allowing a LLM to control an agent’s behavior via specific prompts (getting there and requires some development, so not out-of-the-box, but has been tested by the GRETA team).

GRETA is not well suited (on its own) to:
* Interaction in which the agent needs to be aware of a user’s avatar or of a complex 3D environment.
* Interactive contexts that require the agent to move around in the environment and/or manipulate objects.
* Very precise performative gestures (such as touching the arm of a user avatar).
* Dynamic animations to react to changes in the environment or the human/avatar behavior.

Should you need to do any of those things, you should consider using GRETA with Unity (in order to still leverage what GRETA is well suited to) or Unity on its own.