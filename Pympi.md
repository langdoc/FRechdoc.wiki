Pympi is a Python package that allows working with ELAN files. Works extremely well, smartly designed. 

## Use example

So I had a situation that forced alignment software created for every speaker individual ELAN files with one tier called 'tier1'. I wanted to merge those into one ELAN file, and that I did with this:

````
import pympi
import glob
import os

elan_files = glob.glob('{}/*.eaf'.format('.'))

new_eaf = pympi.Elan.Eaf()
new_eaf.add_linguistic_type(lingtype='utterance', timealignable=True)

for eaf in elan_files:
    eaf_ob = pympi.Elan.Eaf(eaf)
    current_tier = os.path.splitext(os.path.basename(eaf))[0]
    eaf_ob.copy_tier(eaf_obj = new_eaf, tier_name = 'tier1')
    new_eaf.rename_tier(id_from = 'tier1', id_to = current_tier)

new_eaf.to_file(file_path = 'test.eaf')
````

So it basically does this:

- Find all ELAN files
- Create an empty ELAN file
- Add the needed linguistic type
- For each ELAN file, take the tier called `tier1` and copy it to the new file and rename
- Save to file

And it produced an ELAN file like this:

![Merged ELAN file](http://i.imgur.com/xgrPEWu.png)

Which corresponds to data in this plot:

![Matched items](http://i.imgur.com/Lh6aJ9h.png)

This is run as later step after another script:

````
for wav in `ls MONO*WAV | egrep 'MONO\-\d\d\d\.WAV+'`
do
  output=$(echo $wav | sed 's/.WAV/-song1.WAV/g')
  sox $wav $output trim 0 284
done

for wav in `ls MONO*song1*WAV`
do
  output=$(echo $wav | sed 's/.WAV/.eaf/g')
  aeneas_execute_task \
     $wav \
     song1.txt \
     "task_language=ukr|os_task_file_format=eaf|is_text_type=plain" \
     $output
done
````

So in principle one just runs:

    bash sox_and_aeneas.sh
    python merge_eaf.py

So the first cuts from the files those seconds and applies the forced alignment into this, and later script accesses the folder song1, populated by the first script.

Please see the folder [FRechdoc/forced_alignment](https://github.com/langdoc/FRechdoc/tree/master/forced_alignment) for the most up to date versions of these scripts.