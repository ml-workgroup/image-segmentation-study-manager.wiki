 - [ ] set up local dev env (docker)


Roles
-----

Each role inherits the priviliges of all subsidiaries.

  1. global admin
        - [ ] user management
            - [x] create
            - [x] delete
            - [x] edit
            - [ ] reset password
        - [x] project management
            - [x] create
            - [x] delete
            - [x] edit (metadata)
  2. project admin
        - [x] assign users to project with role
        - [x] remove users from project
        - [ ] manage data pool
            - [x] create images
            - [x] delete images
            - [x] edit metadata
            - [ ] purge segmentation data
            - [x] set / reset status
            - [ ] add / remove automatic segmentation (model)
        - [x] manage splits
            - [x] create
            - [x] delete
            - [x] edit metadata
        - [x] manage model versions
            - [x] create
            - [x] delete
            - [x] edit metadata
        - [ ] manage perfomance metrics
            - [ ] create
            - [ ] remove
            - [ ] edit metadata
  3. reviewer
        - [x] queue image for manual segmentation (segmentation pool / individual user)
        - [x] review manual segmentation
            - [x] accept
            - [x] reject (with message / reason)
        - [x] assign image to specific split (training, testing, validation ...)
        - [x] reset image status
  4. user
        - [x] claim image from segmentation pool (will be assigned to user)
        - [x] create / modify manual segmentation
        - [x] send finished manual segmentation to reviewer (with message)