I used AI in this project to read the project instructions and prepare the repository by scaffoliding the notebook and help me set up a local python environment. I asked it to set up the code provided. 

I also asked it to help me articulate responses based on my raw observations of the data in a more readable and coherent way. 

## A refusal

the agent suggested I add a requirements.txt file that outlines what libraries are used in this project. I declined and opted to just let the notebook stand for itself. The agent also suggested a course-wide .venv, which I again declned in favor of a repo specific .venv because different assignments required different dependencies, and some required none. it felt more manageable to just create the venv and then nuke the dependency cache later on.

## What I don't yet know

I get what goes in and out of the np.linalg.lstsq method, but I think that the way that it actually calculates coefficients is still not something that I could explain to somebody else. I get what the predictions mean, but the math that is happening in-between is largely a black-box.





# AI Use Week 8

I asked AI to help me read through the project directions and ensure that I had properly scaffolded out the new cells and provided code cells. I asked for the agent to ensure that tensorflow was properly configured within the python .venv.

## A Rejection
The AI agent thought that the goal was to fully rewrite the provided code cells, after double checking the provided information, I determined that this was not the case and that those cells were load-bearing.

## Something I don't yet know
The larger model did have some headway over the smaller model. I'm wondering what constitutes the 'floor' that can possible be learned. are there any easy ways to tell if a model is model-constrained and cannot learn the relationships, or information constrained and learned all it can in an easy way?