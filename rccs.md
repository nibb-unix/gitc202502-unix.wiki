ccfep 上で実行する。新たなディレクトリを作って、入力ファイルをコピー

    $ cd
    $ mkdir jsub_test
    $ cd jsub_test
    $ cp ~/gitc/data/5_NGS/eco.fastq .
    $ cp ~/gitc/data/5_NGS/ecoli_genome.fa .

jsub用スクリプトを作成

    $ emacs exec_bowtie2.sh

exec_bowtie2.sh の内容

    #!/bin/sh
    #PBS -l select=1:ncpus=8:mpiprocs=1:ompthreads=8
    #PBS -l walltime=1:00:00
    cd ${PBS_O_WORKDIR}
    bowtie2-build ecoli_genome.fa ecoli
    bowtie2 -p ${NCPUS} -U ecoli.fastq -x ecoli -S ecoli.sam

`${PBS_O_WORKDIR}` にはqsubを実行しているカレントディレクトリ名、`${NCPUS}`には２行目で設定した本ジョブで使用するCPU数(8)が入る。

jsub で実行

    $ jsub exec_bowtie2.sh

実行状況の確認。何も出力されなければ終了している。

    $ jobinfo

ログアウトしてリモート端末に戻る

    $ exit

ファイルコピー （ccfepからローカル端末のカレントディレクトリ上へ）

    % scp user@ccfep.ims.ac.jp:jsub_test/ecoli.sam .
