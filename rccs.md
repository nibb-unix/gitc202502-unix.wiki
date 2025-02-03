rccs 上で実行する。新たなディレクトリを作って、入力ファイルをコピー

    % cd
    % mkdir jsub_test
    % cd jsub_test
    % cp ~/gitc/data/5_NGS/ecoli.fastq .
    % cp ~/gitc/data/5_NGS/ecoli_genome.fa .

jsub用スクリプトを作成

    [zzz@ccfep2 jsub_test] emacs exec_bowtie2.sh

exec_bowtie2.sh の内容

    #!/bin/sh
    #PBS -l ncpus=8
    cd ${PBS_O_WORKDIR}
    bowtie2-build ecoli_genome.fa ecoli
    bowtie2 -p ${NCPUS} -U ecoli.fastq -x ecoli -S ecoli.sam

`${PBS_O_WORKDIR}` にはqsubを実行しているカレントディレクトリ名、`${NCPUS}`には２行目で設定した本ジョブで使用するCPU数(8)が入る。

qsub で実行

    [zzz@ccfep2 jsub_test]$ jsub exec_bowtie2.sh

実行状況の確認。何も出力されなければ終了している。

    [zzz@ccfep2 jsub_test]$ jobinfo

ログアウトしてリモート端末に戻る

    [zzz@ccfep2 jsub_test]$ exit

ファイルコピー （rccsからローカル端末のカレントディレクトリ上へ）

    % scp zzz@ccfep.ims.ac.jp:jsub_test/ecoli.sam .
