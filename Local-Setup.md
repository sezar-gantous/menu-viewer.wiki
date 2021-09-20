## Before starting
1. Create a Docker account: https://hub.docker.com/signup
2. Download and install: https://docs.docker.com/docker-for-mac/install/
3. For **VS Code**  users you can install Docker extension made by Microsoft
   1. ![Screen Shot 2019-07-03 at 3 02 24 PM](https://user-images.githubusercontent.com/48221165/60618315-d927b900-9da3-11e9-9486-ea346697c954.png)

5. git checkout the project: `git clone git@github.com:sezar-gantous/menu-viewer.git`
6. Make sure that you're not running anything on port `3100` and `8888`
7. Create a `.env` file in the root add the following
   1. `REACT_APP_MenuDB_API=http://localhost:8888` 

## Instructions

1. In project's root directory start the container:
   1. `docker-compose up`
1. Once it's up you can navigate to `http://localhost:3100`