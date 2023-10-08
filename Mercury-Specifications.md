# Mercury Specifications
## File Format
Mercury packages should be XZ or ZST compressed files ending in ```.tar.xz```

## Depends
There should be a file named ```depends``` in the **root** directory of the package

## Structure
In the root directory should be a folder with the same name of the package and the tar.  Inside that should be any files containing metadata. This folder is also representative of the root filesystem, here is an example tree
```template.tar.xz
- template
 -- depends
 -- usr
  ---lib
    ---- libpackage.so.1
 -- etc
  --- template.conf
```

## Postinst and other metadata
```postinst``` -  Run immediately after installation of a package and after updating a package. DO NOT use this for 'super-base' packages like glibc as those packages are first installed in a limited mercury environment without post-install support.
```postupdate``` - Run only after an update, you can use this for 'super-base' packages.
```prerm``` - **Not Functional Yet** Will be run before removing a package
```postrm`` - **Not Functional Yet** Will be run after removing a package