What follows is the content of the script that we ran on a freshly checked out copy of the 'modular' bzr branch in CCP4forge (named modular2 in order to keep a separate copy that we could restore as our attempts at hosting big files on lfs failed). 

rm -fr modular  
cp -R modular2 modular  
cd modular  
git init  
git lfs install  
git lfs track "*.mrc"  
git lfs track "*.ccp4"  
git lfs track "*.pdb"  
git lfs track "*.mmcif"  
git lfs track "*.mtz"  
git lfs track "*.map"  
git add .gitattributes  
bzr fast-export --plain . | git fast-import  
rm -fr .bzr  
git add -A  
#git lfs migrate import --include="*.mrc"  
#git lfs migrate import --include="*.mtz"  
#git lfs migrate import --include="*.map"  
git lfs status  
git config --global user.name "Jon Agirre"  
git config --global user.email "jon.agirre [at] york.ac.uk"  
git commit -m "Imported bazaar to git"  
#git rm -f --cached unittests/test_data/emd_3407.mrc   
#git commit --amend -CHEAD  
git remote add origin https://github.com/clipper-python/clipper-python.git  
git lfs push --dry-run origin master  
#sleep 3  
git push -u origin master   