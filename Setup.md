```
conda create -y --name py27 python=2.7 && conda activate py27
bash get_conll_data.sh /mnt/nfs/work1/mccallum/LDCData/ ontonotes-release-5.0 data
bash get_third_party.sh

conda create -y --name wl-coref python=3.7 openjdk perl
conda activate wl-coref
python -m pip install -r requirements.txt

mkdir checkpoints
for dataset in ontonotes tiny preco litbank
do
  mkdir -p preprocessed_data/$dataset
done

python convert_to_jsonlines.py data/conll-2012/ --out-dir preprocessed_data/ontonotes
mv preprocessed_data/ontonotes/english_development.jsonlines preprocessed_data/ontonotes/english_dev.jsonlines


cd original_data/tiny
bash prep_data.sh
cd ../../

cd original_data/litbank
git clone https://github.com/dbamman/litbank.git
python prep_data.py
cd ../../


cd original_data/preco
# Get PreCo_1.0 into this directory
python prep_data.py

cd original_data/craft
git clone https://github.com/UCDenver-ccp/CRAFT.git
cd CRAFT
# You might have to do this part somewhere where you can install Boot
brew install boot-clj
boot build



for dataset in ontonotes tiny preco litbank
do
  python convert_to_heads.py --d preprocessed_data/$dataset
done

```