```txt
Projekt
    review
        all
        to review
            Fall 1
                <d> automatic segmentation
                        model 1.nii.gz
                        model 2.nii.gz
                <f> image.nii.gz
                <f> mask.nii.gz
                <fn> accept
                <fn> reject
            Fall 2
            Fall n
    segmentation
        queued
            Fall 1
            Fall 2
            Fall n
                <f> image.nii.gz
                <fn> assign to myself
        todo
            Fall 1
            Fall 2
            Fall n
                <d> automatic segmentation
                        model 1.nii.gz
                        model 2.nii.gz
                <f> image.nii.gz
                <f> mask.nii.gz
                <fn> submit segmentation
        all
            Fall 1
            Fall 2
            Fall n
    administration
        all
            Fall 1
            Fall 2
            Fall n
                <fn all delete operations perform a deletion of the object >
                <fn all create operations perform a creation of the corrosponding object>
                <d> automatic segmentation
                        model 1.nii.gz
                        model 2.nii.gz
                        model 13.nii.gz
                <f> image.nii.gz  (if deleted, the whole case gets deleted)
                <f> mask.nii.gz
        upload
            <fn> acc.nii.gz (acc = accession number, only image upload)
ToDos:
```