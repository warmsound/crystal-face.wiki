## round-240x240 (base)
### vivoactive3
The original layout was done on `round-240x240`, specifically `vivoactive3`, as this was the watch I actually owned - no better testing than to "dog food" your own code! However, in hindsight, doing the base layout for one of the largest watch faces would mean cramming drawables into smaller layouts when porting to other watches. This risks losing the original goal of crystal clarity.

Base set of resources includes layout, text and icon fonts, properties and settings.
### approachs60
When moving to other `round-240x240` devices, immediately hit a snag with `approachs60`, as the watch does not support floors climbed (goal meter), nor HR (data field). So these needed to be removed from the settings, and alternative default property values set. In case of a rogue unsupported setting, a goal meter can show a single segment with a greyed-out icon.

### d2charlie, descentmk1, fenix5, fenix5x, fr645, fr645m, fr935
The remaining `round-240x240` watches worked as per `vivoactive3`.