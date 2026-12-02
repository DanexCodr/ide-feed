If “to err is human,” you could say robots are superhuman. They’re more error-prone than we are, even when tasked with things like home and factory chores that we might consider easy.

One reason for these mistakes is that robots struggle to extract relevant details from the past and act on them in real-time, even with vision-language models (VLMs), which interpret visual inputs, such as videos and images, along with natural language.

Recent approaches use AI agents, which are semi-autonomous programs based on VLMs, that, in this case, decide when robots should interpret specific details from a long history of camera frames. However, this can lead to errors, high compute costs, and poor reactivity.

A new approach, called “Workspace Models” from researchers at MIT’s Computer Science and Artificial Intelligence Laboratory (CSAIL) and Carnegie Mellon University’s Machine Learning Department (MLD), reformulates the agentic pipeline used to compress history for robots. Instead of relying on a VLM to search through data on the spot, these large VLMs do the reasoning offline. During that process, these models teach the robot how to memorize key details by training a smaller module (also called the Workspace Model) that enables robotic arms, for example, to plan their next move in milliseconds in response to changes in their environment.

**Two heads are better than one**

Workspace Models learn how to recall key details by essentially converting a history of observations into high-dimensional data points, called “latent vectors,” which encode information relevant for predicting future actions. At training time, this involves two VLMs: one to review videos, while another extracts spatial data from the images in the video. The Workspace Model is tasked with compressing the observations it’s seen so far into latent vectors that effectively contain this “salient” information picked earlier by the VLMs. The Workspace Model then trains another small model, called a policy, that predicts actions from the latent vectors.

At test time, the Workspace Model and a policy work in tandem to achieve fast responsiveness to what it sees on camera. That’s because the VLMs offloaded a kind of muscle memory to a more lightweight model. Without much thought, the robot can quickly place a block, for example, back in a drawer, simply by reacting to changes in visual and position-based inputs.

Nitish Dashora, a CSAIL researcher and lead author on a [paper](https://arxiv.org/abs/2609.20820) presenting on this, says the system provides a considerable latency (how quickly the robot can react) upgrade over agentic approaches. “Today we’re seeing more people use frontier models to power robots, but they take a long time to run,” adds Dashora, who is also a PhD student in MIT’s Department of Electrical Engineering and Computer Science (EECS). “If we want robots to surpass human performance one day, we might want to look towards a lighter, more compact system to do tasks, like what you see with our approach.”

Their experiments show the performance upgrade Workspace Models give robots. Across virtual and real-world tests on a robotic arm, the system successfully picked up and put away cubes about 92 percent of the time, roughly 25 percentage points higher than the next-best approach, which used an agent to look up particular keyframes. The reason? CSAIL and MLD’s system encoded salient details better than its competitors.

In these demos, the Workspace Models system was the fastest among models capable of long-term memory reasoning. And that skill would be especially useful in dynamic environments like kitchens, where a robot would need to quickly recall salient info when doing memory-intensive chores.

**A “latent harness”**

While CSAIL and MLD’s approach doesn’t use AI agents, it potentially clarifies their role in operating robots.

“It might be more efficient if agents don’t actually control robots,” Dashora says. “They could instead act as meta-learners, orchestrating what the models learn.” The agents would basically choose which muscle memory skills to give a robot, helping the machine do chores as humans do: without thinking too hard about it.

Dashora and his colleagues’ system also puts a spin on key infrastructure within AI agents called “harnesses.” They typically strap a model into a particular task and decide when to call tools. Workspace Models flip that: frontier models decide offline which computations matter, and those are distilled into lightweight modules.

The system could unlock further gains in efficiency and accuracy with a few tweaks. Currently, it takes in long sequences of inputs that scale up computation, but a recurrent approach could reduce overhead by ensuring the system takes in less data. And to improve Workspace Models’ spatial understanding and task execution, the team intends to train it using robotics-specific VLMs.

Pulkit Agrawal, MIT EECS associate professor and CSAIL principal investigator, is another author on this paper who views the work as a novel approach to robot memory. “It's often the case that a robot’s next action depends on something it saw many steps ago, but how can it learn what to remember? The naive solution of simply keeping all experience in memory doesn't work because robotics is data-constrained, and it requires a lot of data to distinguish what memory is important,” he says. “If robots are unable to make this distinction, they can overfit and fail when they have to manipulate new objects, function in new environments, and be reliable in the messy real world. Workspace Models provide a solution to this problem.”

“During inference, large-scale foundation models can form agentic harnesses to iteratively answer questions by making robots actively engage with the environment. But they’re slow and computationally expensive,” adds Sarvesh Patil, a robotics researcher at Carnegie Mellon who wasn’t involved with the paper. “Workspace Models amortize both of these costs to training time and mitigate the need for deliberative supervision at inference, resulting in tremendous time and cost savings at deployment. In the future, we can have robotic policies with long-term memory and reasoning via workspace models, working in real time to make robots safer and more effective in their environments.”

This project was supervised by Agrawal, who leads the Improbable AI Lab at CSAIL, and Max Simchowitz, a former postdoc at CSAIL who is now an assistant professor at Carnegie Mellon. They wrote the paper with Dashora, Carnegie Mellon master’s student Douglas Chen, and two CSAIL affiliates: Idan Shenfeld Amit SM ’24, PhD ’26 and Technical Associate John Marangola. They presented their work at the Conference on Robot Learning in November.

The research was supported, in part, by Korea’s Ministry of Trade, Industry, and Energy, and is based on work supported by the U.S. National Science Foundation.