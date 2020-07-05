 - [ ] set up local dev env (docker)


Roles
-----

Each role inherits the priviliges of all subsidiaries.

  1. global admin
        - [ ] user management
            - [ ] create
            - [ ] delete
            - [ ] edit
            - [ ] reset password
        - [ ] project management
            - [ ] create
            - [ ] delete
            - [ ] edit (metadata)
  2. project admin
        - [ ] assign users to project with role
        - [ ] remove users from project
        - [ ] manage data pool
            - [ ] create images
            - [ ] delete images
            - [ ] edit metadata
            - [ ] purge segmentation data
            - [ ] set / reset status
            - [ ] add / remove automatic segmentation (model)
        - [ ] manage splits
            - [ ] create
            - [ ] delete
            - [ ] edit metadata
        - [ ] manage model versions
            - [ ] create
            - [ ] delete
            - [ ] edit metadata
        - [ ] manage perfomance metrics
            - [ ] create
            - [ ] remove
            - [ ] edit metadata
  3. reviewer
        - [ ] queue image for manual segmentation (segmentation pool / individual user)
        - [ ] review manual segmentation
            - [ ] accept
            - [ ] reject (with message / reason)
        - [ ] assign image to specific split (training, testing, validation ...)
        - [ ] reset image status
  4. user
        - [ ] claim image from segmentation pool (will be assigned to user)
        - [ ] create / modify manual segmentation
        - [ ] send finished manual segmentation to reviewer (with message)