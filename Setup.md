```
conda create -y --name py27 python=2.7 && conda activate py27
bash get_conll_data.sh /mnt/nfs/work1/mccallum/LDCData/ ontonotes-release-5.0 data
bash get_third_party.sh

conda create -y --name wl-coref python=3.7 openjdk perl
conda activate wl-coref
python -m pip install -r requirements.txt

mkdir -p preprocessed_data/ontonotes
python convert_to_jsonlines.py data/conll-2012/ --out-dir preprocessed_data/ontonotes
mv preprocessed_data/ontonotes/english_development.jsonlines preprocessed_data/ontonotes/english_dev.jsonlines
python convert_to_heads.py --d preprocessed_data/ontonotes

cd original_data/tiny
bash prep_data.sh


```