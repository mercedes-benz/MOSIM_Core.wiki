# What are Unity Animators? 

Unity uses a state-machine allowing to combine different animation clips and blend trees with simple transitions. Using the animator and additional scripting, simple animation clips can be combined to simulate more complex behavior. For example, we can combine three individual clips waving to the front, left, and right in a blend tree and combine them, depending on the goal direction relative to the current forward-facing direction. 

![Mecanim Animator Controller from the Unity Manual](https://docs.unity3d.com/uploads/Main/MecanimAnimatorControllerWindow.png)

Although you can utilize MMUs to execute simple animation clips, using such standard tools as the Unity Animator Controllers are beneficial in multiple relations: 
1. it is computationally more efficient
2. there is a higher-level of control for the mmu developer
3. the combination of animation clips can be visually investigated
4. a better MMU can be created, being able to simulate behavior with different goals and in different environments

The resulting MMU would be not only able to replay a single motion capture clip (e.g. wave to the front), but to simulate human behavior based on the environment and the goal (e.g. wave in the direction of any goal position). 

Unity Animator Controllers are further described in the [Unity Manual](https://docs.unity3d.com/Manual/class-AnimatorController.html)

## Example Unity Animator: Waving
As an example, we created a Waving MMU, which should wave in the direction of a goal in front of the character. For this purpose, three motion capture clips have been capture, post-processed and exported as FBX files. See [From MoCap to MMU](./From-MoCap-to-MMU) for more information.

### Importing Animations into Unity
* Importing FBX
* Setting humanoid Rig
* duplicating animation clips
* baking position / setting position

### Creating an Animation Controller and Blend Tree
* create a new animation controller
* create a new idle state
* create a new blend tree (linear)
* set blending weight to -1 (right), 0 (front-facing), +1 (left) waving
* renaming blending weight to WaveBlend, setting transition to idle

### Creating an example script to test waving
* create a new monobehavior
* get goal direction in local coordinates
* set blending weight based on normalized goal direction