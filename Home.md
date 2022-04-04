# Adding Support for the Camo System
This is not a plug and play Addon. You, the developer, need to add support to the material that you want this to be on.
To add support, simply add this material proxy below:

```
	SnowTFCamo
	{
		prefixstring "snowysnowtime/camos/camo"
		strength "1"
		darken "1"
	}
```

* **Do not touch prefixstring.** It defines where the camos are located. Unless you have a similar or EXACT count of camos, I highly suggest NOT to touch it.
* **Strength** value determines how powerful it is on the material. Too high and it looks bad, and too low makes it transparent. Pick one that fits your weapon.
* **Darken** value controls how bright the material is. You will often need to darken your material for the camos to look correct.
Note that the darken value is INVERSE, the higher it is, the darker it is. This may be updated in the future.