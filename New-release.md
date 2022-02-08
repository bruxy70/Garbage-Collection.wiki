## Summary
Earlier this year, I introduced a major change in direction, starting with version 4.0. In the past, I added a number of different options to configure the schedule. But as I kept adding more and more options, it started to make the whole thing hard to configure. People were confused. And it was also making it quite fragile - adding a new thing often broke other things. So I decided to stop adding more and more features and started rejecting them, and I planned to come up with a better way.

So with the version 4.0, I allowed modifying the schedule by calling a set of services, triggered by an entity update event. And I started creating blueprints to replace the earlier functionality and to address some of the feature requests you had in the past. Also, it allowed for anyone to contribute and share their blueprint with the others (and we already have the first one on the list).

The blueprints already have **more flavors** than the integration allowed before. There are [10 different blueprints](https://github.com/bruxy70/Garbage-Collection/blob/master/README.md#blueprints-for-manual-update), often allowing a slightly different treatment for the same situation - such as public holidays. I am so excited that the plan actually works.

Then, I finally decided to stop the support of configuration in `configuration.yaml`. This was crucial as I planned to further simplify the configuration, and I needed to have version management with automatic migration.

All of that was to get ready for what is coming in this release - a major simplification of the configuration, as well as refactoring and code simplification. Before, the configuration had a different number of steps for each flavor, and it was quite confusing. Often, I got bug reports that some configuration options are missing, because people were confused. It is now much simpler - the configuration has 2 steps: in the first step you configure the frequency and common parameters, in the second the parameters depending on the frequency. The interface is has been cleaned up to be more clear, and the documentation has been updated.

So the theme for this update is the simplification (but allowing even more flexibility than before, for those who need it). I think it goes in hand with the overall Home Assistant topic for this year - Streamlining Experiences. It is actually quite fun that we arrived to the same point at the same time. So here is what is coming: 

## Breaking change
- Removal of the obsolete parameters (see documentation - also shows as errors in the log file after the first start, if you still use them). This is for offset, include/exclude dates, and Public Holidays - that are now replaced by Blueprints.

## Changes
- Major simplification of the configuration. It is now (always) in two steps - in the first one you select the frequency and parameters that are always the same. In the second step, the parameters depending on the frequency. I think I made the GUI crisper and cleaner.
- For the parameters requiring a list of values, I no longer require a comma separated list, but provide a checkbox-style list. I hope you'll appreciate it.
- Automatic migration of the configuration parameters (possible thanks to the move from YAML to Config Flow). Much simpler and more reliable (hopefully).
- Major simplification of the configuration code (thanks to depreciation of the parameters, and YAML config).
- Registering it properly as a device
- Added `DOWNLOAD DISGNOSTICS` to the device page. This gives a nice overview of all configuration parameters and simplifies bug reporting. Please use it when reporting a bug.

![image](https://user-images.githubusercontent.com/44951610/152593102-eb438600-4720-470b-9ac9-06775584e256.png)
