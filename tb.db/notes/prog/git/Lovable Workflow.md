
---

This guide outlines a comprehensive workflow that integrates different tools for each stage of development. The focus is on the strategy and purpose of each phase, with version control serving as the central thread that connects everything together.

Thank you **Heena**, **Shannon**, **Seth** and **Tali** for helping me through this and providing plenty of ideas and support.  


---

## Workflow Overview

1. **Phase 1: Planning & Prototyping**: I use **Gemini** to brainstorm and plan, then **Lovable-dev** to build the initial prototype. The result of this phase is always synchronized with the main project repository.
    
2. **Phase 2: Feature Development**: I switch to **Cursor** or **Windsurf** to add specific features, clean up code, and reformat. This work is done in an isolated environment to protect the main project.
    
3. **Phase 3: Merging & Finalizing**: I integrate the completed feature into the main project, update the central repository, and clean up my workspace.
    

---

## Phase 1: Planning & Prototyping

This phase is for high-level design and initial implementation, ensuring your main project repository is always up-to-date with your latest ideas.

1. **Planning and Brainstorming (Gemini)**
    
    - The process begins here with conceptual development. You use this platform to break down a project or a new feature into manageable steps. This is where you think through the problem, define the goals, and outline the general structure of the solution and ultimately, generate the Lovable prompts.
        
2. **Initial Prototyping (Lovable-dev)**
    
    - You then move to **Lovable-dev** to build the first working version or visual prototype of your project. This tool allows you to quickly translate your plans into a tangible form, whether it's a user interface or a foundational code structure.
        
3. **Saving the Prototype to the Main Repository**
    
    - The unique aspect of this workflow is that your work from Lovable-dev is automatically saved and synchronized with the project's central repository. This means the main project always reflects the latest prototype you've been working on, making it the up-to-date foundation for all subsequent work. (see [[Single-user Git Guide]])
        

---

## Phase 2: Feature Development & Cleanup

This phase is for detailed implementation and code refinement, which is always done in a safe, isolated environment.

1. **Get the Latest Code and Isolate Your Work**
    
    - Before you begin, you first need to get the latest version of the project from the central repository to your local machine using git to download and sync from GitHub. (see [[Single-user Git Guide]])
        
    - You then create a new, git branch specifically for your new feature. This is a critical step because it allows you to make changes without affecting the main project, which is still connected to Lovable-dev.
        
2. **Develop the Feature and Save Your Progress**
    
    - You use **Cursor** or **Windsurf** and their AI agents to write and amend the code for your feature.
        
    - As you complete logical chunks of work, you save a snapshot of your progress using git. This acts as a version history for just your new feature. You also back up this isolated workspace to a central location to protect your work.
        
3. **Code Cleanup and Reformatting**
    
    - Before concluding this phase, you dedicate time to refining your code. This involves applying consistent formatting and cleaning up any temporary code. This step is a conscious effort to improve the quality and readability of your work, and it's captured in a specific, separate snapshot in your history. For example,
```
Reformat this code according to best practices.
```

```
Please reformat this entire file to improve readability. Ensure indentation is consistent, wrap long lines, and add JSDoc comments to any functions that are missing them. Also, check for and remove any redundant code.
```
```
For this selected function, please refactor the code to make it more concise and readable without changing its output. Apply standard formatting and add comments to explain the logic.
```

---

## Phase 3: Merging & Finalizing

This phase is about integrating your finished work back into the main project and cleaning up your workspace.

1. **Synchronize and Integrate**
    
    - First, you update your main project to ensure it contains any recent changes that may have come from Lovable-dev.
        
    - You then integrate your completed feature into the main project. This process combines the history of your isolated workspace with the history of the main project, creating a single, cohesive version.
        
2. **Update the Central Repository and Tidy Up**
    
    - Once the project is fully integrated on your local machine, you synchronize these changes with the central repository. This makes your new feature official and accessible.
        
    - Finally, you close your isolated workspace, as the work is now part of the main project. This keeps your project environment organized and clutter-free.
        

---

## Final Thoughts

This structured workflow allows you to move seamlessly between different development phases and tools. By using version control as the connecting thread, you ensure that your project is always well-organized, your work is always backed up, and the main project remains stable while you experiment and build new features.
