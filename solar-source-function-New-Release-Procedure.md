For the purposes of this documentation, the assumed solar-source-function release version is v1.5. The steps for a new release are:

1. Push new code to a branch and submit merge/pull request:

```
git clone --recursive git@github.com:AER-RC/solar-source-function.git
cd solar-source-function
git branch v1.5
git checkout v1.5
... (copy over modified files)
git commit -a -m 'code changes for solar-source-function v1.5'
git push origin v1.5
```

Merging and pulling should be done in the [web interface](https://github.com/AER-RC/solar-source-function/branches).

Alternatively, commit and push new code to master branch:

```
git clone --recursive git@github.com:AER-RC/solar-source-function.git
cd solar-source-function
... (copy over modified files)
git commit -a -m 'code changes for solar-source-function v1.5'
git push origin master
```

2. Draft a [new release](https://github.com/AER-RC/solar-source-function/releases). Tag and Release Title should be `v1.5`, and Target should be `master`. What's New bullets should be added in description.

3. Update Wiki pages (certainly [What's New](https://github.com/AER-RC/solar-source-function/wiki/What's-New), possibly others like [References and Publications](https://github.com/AER-RC/solar-source-function/wiki/References-and-Publications))

4. update `README.md` files ([Cloning the Latest Release](https://github.com/AER-RC/solar-source-function#cloning-the-latest-release-) section and anything else that might refer to previous release)

5. Download Release/Tag into `/nas/project/rc_static/models/aer_solar-source-function` or model of interest

```
mkdir solar-source-function_v1.5
cd solar-source-function_v1.5
wget --output-document solar-source-function_v1.5.tar.gz https://github.com/AER-RC/solar-source-function/archive/v1.5.tar.gz
tar xvf solar-source-function_v1.5.tar.gz
mv solar-source-function-1.5/ extract_solar
```

6. Local version update

This procedure is identical to the one for [LBLRTM](https://github.com/AER-RC/LBLRTM/wiki/LBLRTM-New-Release-Procedure).

```
% pwd
/nas/project/rc/rc1/extract_solar_local_version
% git pull
```