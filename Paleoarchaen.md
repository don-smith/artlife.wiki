Inspired by an era when life began on Earth, this milestone aims to start small as it's also modelling the beginning of life. The target lifeform is **Cyanophyta**, also called [Cyanobacteria][3]. This is a [prokaryotic][4] [photoautotroph][5] that uses [photosynthesis][6] for energy production and [binary fission][7] for reproduction. These qualities made it a compelling choice to start with since these characteristics are realistic, realitively less complex, easier to build upon in future eras, and have potential for some nice visualizations. They also have a significant impact on their ecology so we can keep them around.

> Cyanobacteria are arguably the most successful group of microorganisms on earth. They are the most genetically diverse; they occupy a broad range of habitats across all latitudes, widespread in freshwater, marine and terrestrial ecosystems, and they are found in the most extreme niches such as hot springs, salt works, and hypersaline bays. Photoautotrophic, oxygen-producing cyanobacteria created the conditions in the planet's early atmosphere that directed the evolution of aerobic metabolism and eukarotic photosynthesis. Cyanobacteria fulfill vital ecological functions in the world's oceans, being important contributors to global carbon and nitrogen budgets.
> [Stewart and Falconer][8]

### Infrastructure Outcomes

* Queuing, pausing, playing of actvity - will postpone time-scale adjustments and zooming for a future era.
* Input parameters for a Cyanophytic ecosystem (Carbon Dioxide, solar radiation, nitrogen, etc). _Still researching._

### Computational Outcomes

* Cell division along an animated path using SVG - need to explore options
* Reproduction of the cells with proximal order - into filaments ([example][9])
* How to represent CO2 and sunlight levels: same throughout ecosystem? varying spacial concentrations? pixel level? with perlin noise?

### Biological Outcomes

* Modeling the phases of metabolic [growth rates][10] given parameterized nutrient concentrations
* Cyanophyta do contain DNA, so they must transfer traits (photosynthetic fitness?)
* Modelling [circadian rhythms][11], which are influenced by cycles of nutrient availability and their genetic disposition.
* I may include trait/gene information transfer late in the Paleoarchaen era, but for now, it's considered a stretch-goal

### Artistic Outcomes

* Generative segmented structures into filaments
* Use of various blue-green hues with meaning applied to alpha channel (fitness)
* Perhaps a fluid visualization for the ecosystem, dots of CO2, and a visual to represent sunlight
* Animation of circadian rhythms (better fitness == more movement)

### Philosophical Outcomes

While I've not yet decided on the philosophical modalities in this Paleoarchaen era, the exercise of conceptualizing the creation of life has had no shortage of philosophical considerations - one being, what inate knowledge to include versus knowledge that must be learned, and how to define the parameters to invoke that learning?



[1]: http://en.wikipedia.org/wiki/Era_(geology)
[2]: http://en.wikipedia.org/wiki/Geologic_time_scale
[3]: http://en.wikipedia.org/wiki/Cyanobacteria
[4]: http://en.wikipedia.org/wiki/Prokaryotic
[5]: http://en.wikipedia.org/wiki/Photoautotroph
[6]: http://en.wikipedia.org/wiki/Photosynthesis
[7]: http://en.wikipedia.org/wiki/Binary_fission
[8]: http://en.wikipedia.org/wiki/Cyanobacteria#cite_note-9
[9]: https://www.google.com/search?site=&tbm=isch&source=hp&biw=1529&bih=933&q=cyanobacteria+microscopic&oq=cyanobacteria+microscopic&gs_l=img.3..0l2.1256.15707.0.18445.4.4.0.0.0.0.298.1024.0j1j3.4.0....0...1ac.1j2.32.img..3.1.273.rw7dTjVmruY
[10]: http://en.wikipedia.org/wiki/Bacterial_growth
[11]: http://en.wikipedia.org/wiki/Bacterial_circadian_rhythms