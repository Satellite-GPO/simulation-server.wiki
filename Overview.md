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
    sim/arloste?type={type}&lat={-90..90}&long={-180..180}&slope={0..180}&aspect={0..360}&viewshed={16 floats 0..90 divided with "," without any spaces}&date={date}&tmax={daily max temperature}&tmin={daily min temp}
    ```
  * slope -- it's just stated that slope is in degrees, so I guess it should be from 0 to 180
  * aspect -- "North 0, clockwise"
  * viewshed -- 8 eastern directions and 8 western beginning from north clockwise
  * date -- in yet undefined format