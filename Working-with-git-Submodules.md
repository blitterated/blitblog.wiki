### Cloning the main repo and sub-modules separately

1. Pull down the main repo

   ```sh
   git clone git@ghbb:blitterated/blitblog.git
   ```

1. Initialize and pull the sub-modules

   * Separately

      1. Initialize the sub-modules

      ```sh
      git submodule init
      ```

      1. Pull the sub-modules

      ```sh
      git submodule update
      ```

   * In one shot

      ```sh
      git submodule update --init
      ```

      Or if there's nested sub-modules

      ```sh
      git submodule update --init --recursive
      ```


### Cloning the main repo and sub-modules in one shot

```sh
git clone --recurse-submodules git@ghbb:blitterated/blitblog.git
```
