# Team Project Reflection – Beta Development

## 1. What parts of the plan did the team perceive to go well in relation to the last stage evaluation?

Overall, the team made considerable progress transitioning from Alpha into Beta development. Several of the core gameplay systems that were established during the previous stage continued to develop, while additional features and improvements were introduced to make the game more complete.

Some of the most successful areas included:

- **Gameplay Mechanics:** The team continued developing the zombie AI, navigation, and round progression systems. The foundation established during Alpha allowed us to expand the gameplay experience and work toward integrating these systems into additional levels.
- **Perk System:** The implementation of the perk system introduced additional gameplay depth by allowing players to change their character's statistics depending on which perks they consume.
- **Power-Up Drops:** The development of a power-up drop system added another layer of gameplay by giving zombies a chance to drop useful power-ups when eliminated.
- **Visual Effects:** Custom grenade explosion effects were developed using Niagara within Unreal Engine 5.8, improving the visual presentation and making combat interactions feel more immersive.
- **User Interface and Graphic Design:** Original UI designs and visual elements were developed to improve the game's presentation and provide a more polished experience.
- **Level Design:** Team members made progress organizing and placing environmental objects throughout the maps, improving the overall appearance and atmosphere of the game.

These accomplishments demonstrate that the team was able to build upon the foundation established during Alpha while introducing additional gameplay features and visual improvements.

## 2. What parts of the plan did the team perceive to go wrong in relation to the last stage evaluation?

Despite the progress made, the team encountered several technical and organizational challenges that slowed development.

One significant issue involved project files becoming corrupted or potentially losing previously completed work. This created additional work for team members who had to recover assets and ensure their contributions were not permanently lost.

Another major challenge involved GitHub branch management and merging changes between team members. Conflicts involving Unreal Engine assets, including Blueprints, UI widgets, and level maps, made it difficult to synchronize everyone's progress. Since many Unreal Engine assets are binary files, resolving conflicts was considerably more complicated than resolving conflicts in ordinary text-based files.

Additional challenges included:

- **Project Restoration:** Recovering missing or conflicting assets after synchronization issues created delays and required additional troubleshooting.
- **Level Integration:** Implementing existing gameplay systems, particularly round progression, into newly introduced levels presented difficulties involving map compatibility and existing functionality.
- **Branch Development:** Working across multiple development branches occasionally resulted in outdated assets, conflicting changes, and delays when integrating everyone's work.
- **Time Management:** Technical difficulties took time away from implementing new features, testing gameplay, and improving existing systems.

Although these issues were frustrating, the team continued working toward resolving them and preserving completed contributions.

## 3. How were the previous evaluations integrated into this latest stage?

The previous stage evaluations helped the team identify areas that needed improvement and provided direction for the transition into Beta development.

During Alpha, the team established several important foundations, including zombie AI targeting and navigation, round progression following zombie eliminations, and the interaction prompt system. These features provided a starting point for expanding the gameplay experience.

For Beta development, the team focused on building upon those existing systems rather than starting over. Additional gameplay mechanics, including the perk system and power-up drops, were introduced to make the gameplay more engaging. We also continued improving the visual presentation through environmental design, custom UI elements, and particle effects.

Previous challenges involving functionality and project organization also emphasized the importance of testing changes and ensuring that assets remained compatible when integrating work from different team members.

The team also recognized the importance of maintaining backups and carefully managing project branches to reduce the possibility of losing completed work.

Overall, the previous evaluations helped guide our priorities by encouraging us to improve existing functionality, introduce additional features, and address technical issues that could affect the final product.

## 4. What would you do differently to improve the collaboration or development process?

If we could approach the development process differently, we would place greater emphasis on communication, organization, and version control from the beginning of the project.

One improvement would be establishing clearer guidelines for GitHub branch management. Team members should communicate before merging major changes, regularly synchronize their branches, and avoid making simultaneous modifications to the same Unreal Engine assets whenever possible.

We would also benefit from:

- **More Frequent Communication:** Providing regular updates about completed work, current problems, and upcoming changes would help prevent misunderstandings and unexpected conflicts.
- **Better Task Distribution:** Assigning specific assets, Blueprints, maps, and systems to individual team members would reduce overlapping work.
- **Consistent Backups:** Maintaining reliable backups before major project updates or merges would make recovering from corrupted files or synchronization issues easier.
- **Earlier Integration Testing:** Integrating and testing individual contributions more frequently would help identify compatibility problems before they become larger issues.
- **Improved Scheduling:** Setting smaller milestones for individual features would make it easier to track progress and identify potential delays before they affect the entire team.

These changes would allow team members to spend more time developing and improving the game instead of troubleshooting avoidable organizational and technical problems.

## 5. Were there any tools or techniques that you did not find helpful in the success of your project development? Why?

Although Unreal Engine 5.8, GitHub, GitHub Desktop, and Git LFS were important tools throughout development, certain aspects of our workflow were not always helpful.

The biggest difficulty was managing Unreal Engine project assets through multiple GitHub branches. Unlike traditional text files, many Unreal assets, such as `.uasset` and `.umap` files, cannot be easily merged when multiple people modify the same files.

Git LFS was useful for storing and transferring these larger assets, but it did not eliminate conflicts when team members made changes to the same files. This sometimes resulted in complicated recovery procedures and additional work to synchronize the project.

GitHub Desktop also became less convenient when dealing with complicated branch conflicts, since some problems required additional troubleshooting through Git Bash.

Another challenge was attempting to integrate newly developed systems into existing maps without first confirming that all required assets and functionality were synchronized.

We would not necessarily remove these tools from the development process because they provided important functionality. Instead, we would change how we used them by establishing clearer branch ownership, communicating before major merges, and maintaining consistent backups.

## 6. Identify the completed stage of development of the intended Beta and address the project schedule to meet the Final Release development deadline.

The team has transitioned from Alpha into Beta development, with several important gameplay systems and visual components completed or actively being integrated.

The Alpha stage established the foundation of the game, including zombie AI behavior, navigation, round progression, and player interaction functionality. During Beta development, the team expanded upon that foundation by introducing additional gameplay mechanics, including perks and power-up drops, while continuing to improve level design, visual effects, and the user interface.

At this point, the project has made meaningful progress toward its intended Beta, but additional integration, testing, and refinement are necessary before considering the Beta fully complete.

To stay on schedule for Final Release, the team should prioritize the following:

1. **Complete Beta Integration:** Ensure that all gameplay systems, including zombie AI, round progression, perks, power-up drops, and player interactions, function correctly across the intended levels.
2. **Resolve Technical Issues:** Address remaining Blueprint errors, map compatibility problems, missing assets, and GitHub synchronization conflicts.
3. **Gameplay Testing:** Conduct repeated playtesting to identify bugs, balance issues, and inconsistencies in gameplay difficulty and progression.
4. **Visual and UI Polish:** Finalize environmental placement, particle effects, user interface elements, and other visual improvements.
5. **Final Release Preparation:** Focus on bug fixing, performance improvements, and overall stability rather than introducing unnecessary new features.
6. **Final Quality Assurance:** Perform a complete playthrough of the game to verify that all intended features work together and that the project is ready for submission.

The remaining development schedule should prioritize completing unfinished Beta functionality first, followed by dedicated testing and refinement before the Final Release deadline.

Overall, the team has made meaningful progress despite encountering technical and organizational setbacks. Moving forward, maintaining consistent communication, managing project assets carefully, and prioritizing integration and quality assurance will be essential to delivering a stable and complete final product.

Credit: Troy, Daylen, Andrew