```shell
#!/bin/bash

# ----------------------------------------------------------------------
# name:         maven_project.sh
# version:      1.0
# createTime:   2016-10-19
# description:  MAVEN打包及启动脚本
# author:       liguodong
# email:        liguodongiot@gmail.com
# github:       https://github.com/liguodongIOT
# ----------------------------------------------------------------------


echo "开始执行脚本..."

if [ ! $# == 2 ]; then

echo "执行脚本文件[ $0 ] 需要传递两个参数：模块名和分支名。"
exit

fi 

projectDir=/home/wossdev/workarea/woss/woss-business-project/
unzipDir=/home/wossdev/unzip/
runtaskDir=/home/wossdev/run-task/

unzipDirSub=${unzipDir}"*"

runtaskModuleDir=${runtaskDir}${1}"/"

runtaskDirSub=${runtaskModuleDir}"*"


echo "正在删除文件夹${unzipDir}的文件..."
echo "${unzipDirSub}"

rm -rf unzipDirSub


echo "即将进入${projectDir}目录下..."
cd ${projectDir}

echo "即将取回所有分支(branch)的更新..."
git fetch

echo "正在查看本地分支..."
git branch

echo "即将切换到分支[ ${2} ]..."
git checkout $2

echo "正在从远程分支[ $2 ]拉取代码到本地..."
git pull origin $2

moduleDir=${projectDir}${1}"/"

echo "即将进入${moduleDir}目录下..."
cd ${moduleDir}

mvn clean && mvn dependency:copy-dependencies && mvn -Pdev package -Dmaven.test.skip=true

targetDir=${moduleDir}"target/"

echo "即将进入打包目录[ ${targetDir} ]..."
cd ${targetDir}

targetFile=${1}"-1.0-SNAPSHOT-all.tar.gz"

echo "即将复制打包文件到目录[ ${unzipDir} ]..."
cp ${targetFile} ${unzipDir}

echo "即将进入${unzipDir}目录下"
cd ${unzipDir}

echo "正在解压缩文件[ ${targetFile} ]..."
tar -zxvf ${targetFile}


echo "即将删除文件夹[ ${runtaskModuleDir} ]的文件"
echo "${runtaskDirSub}"

rm -rf ${runtaskDirSub}

#runtaskModuleDir=${runtaskDir}${1}"/"


echo "正在移动[${unzipDir}]目录下的文件到[${runtaskModuleDir}]目录下..."

mv ${unzipDirSub} ${runtaskModuleDir}

runtaskModuleShellDir=${runtaskModuleDir}"shell/"

echo "即将进入[${runtaskModuleShellDir}]目录下..."
cd ${runtaskModuleShellDir}

echo "即将修改WOSS业务项目的[${1}]模块执行脚本权限..."
chmod 777 *.sh

echo "即将启动WOSS业务项目的[${1}]模块执行脚本..."
./start.sh &


echo "执行脚本结束..."
```