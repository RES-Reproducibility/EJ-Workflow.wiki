Welcome to the wiki of RES replicators!


## Here we collect some FAQs

> To what extent are we supposed to modify the code to make it run?

In principle the code should run as is. Of course your job is to test this and figure out what could be changed to make it run. In particular, small modifications like fixing a wrong path should always be done. **It's very important that you keep track of the changes you make to the code base** and that you mention those in your report. Obviously `git` is the right tool for that.

*Examples*:

Matlab: Author puts `load tables\Tables_AR_MSE_Size.mat`. You change and report `load 'tables/Tables_AR_MSE_Size.mat'` or `load(fullfile(pwd, 'tables', 'Tables_AR_MSE_Size.mat'))`


<br>
<br>


### Matlab FAQs


> Author code contains `parpool(12)` (which breaks as soon as the machine does not have at least 12 cores) - can I change it to `parpool()`  which takes as default the number of cores of the machine.

Yes. Add to report.



<br>
<br>


### FAQ about IRB and experimental Documentation

> is the IRB approval document the same thing as an ethical clearance certificate provided by the author's institution? I'm looking at the ethical clearance certificate provided by XXXX for EJ but there is no writing about it being from the IRB.

It depends if we can identify the person who signed as equivalent to the IRB officer.

<br>
<br>

> is `.RData` non proprietary data format?

Yes. It's the `R` internal storage format (similar to `.Rds` and `Rda`). In general, stata `.dta`, matlab `.mat` are the most common culprits, which should be supplied as `.csv` or other formats (`.Rds` and `Rda` would work!)

<br>
<br>

> If the authors conduct their own experiment to generate data, they don't have to cite that data, correct?

Correct. They have to cite all external data (including data generated in their or other researchers' previous experiments).

<br>
<br>

> Where can I find the uploaded files in _nuvolos_?

in the `/files` folder.
![image (5)](https://github.com/RES-Reproducibility/EJ-Workflow/assets/1021558/1eabccde-778f-4b98-a78c-9be735e5669f)


 