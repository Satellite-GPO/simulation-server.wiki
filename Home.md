# Server API

* GET requests
  * [ ] **Common format** of simulation request
    ```
    sim?type={type}&lat={-90..90}&long={-180..180}
    ```
  * type -- what user want to get. Type can only be `radiation` for now
  * Latitude and longtitude's signs are same as at XY  plane: Nothern hemisphere is positive latitude, Southern is negative. Eastern hemisphere is positive latitude, Western is negative. Format is yet undefined
  * [ ] **Backwards compatibility format** to behave exact same as arloste.cpp
    ```
    sim/arloste?lat={-90..90}&tmax={daily max temperature}&tmin={daily min temp}
    ```