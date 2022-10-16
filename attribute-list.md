the attribute list

the formatting should be similar to the tf2 custom attribute starter pack, and should include any dependencies the attribute may have.

note: some attributes may be modified over time. changes _should_ be made under each attribute, and within each release.

### `fan style knockback`

* does knockback to the user of the weapon.
* provided by on `fan_style_knockback.smx`
* the settings are very strange due to the fact i "borrowed" the code from some place i don't remember and apparently that place was really, really jank.
* attribute value is is a varstring with the following options:
    * `direction` decreasing this decreases the overall velocity of the self knockback, and the closer to zero this is, the more of that knockback is done vertically. this can be set to a negative integer. positive numbers send the user forwards.
    * `strength` an overall multiplier to the knockback, can be set to negative.
    * `onhit` setting this to zero makes the knockback happen when the user fires the weapon. setting this to one makes the knockback happen whenever the weapon registers damage as being dealt.
* requires [tf2 custom attributes starter pack gamedata](https://github.com/nosoop/SM-TFCustomAttributeStarterPack/tree/master/gamedata)
* note to self: fix this spaghet