This repo contains the public content of a virtual lab in NaaVRE.
You can choose whether to make this repo public or private when starting the development of your virtual lab.
Once you want to share the content of this repo with the users of your virtual lab, we recommend to make sure this repo is public.
Anyone logging in to the virtual lab will have all the content of this repo available in `/home/jovyan/Virtual labs/[dirname of the virtual lab]/Git public`.

### File structure
We advise you to structure files in the following folders:
- `codebase/` for Jupyter notebook files.
- `documentation/` for tutorials and documentation.
  - `images/` for images 
- `workflows/` for workflow (`.naavrewf`) files.

### Branching 
A single branch, usually main, will be pulled into the virtual lab when users start it. We recommend that you develop new features on a a different branch and create a pull request to merge it into the main branch when you want to updates to become available to all virtual lab users.