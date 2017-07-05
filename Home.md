### 動作確認:
* postfix-2.6.6 (CentOS 6.9)
* python 3.4, 3.5

### 使い方：
    python3 PostfixLogParser.py --inputs=/var/log/maillog*.gz --outputdir=export --compressed=Y --year=2017 --export-type=TSV

    - inputs      : 解析対象とするログファイルを指定してください
    - outputdir   : 指定したディレクトリに、解析結果が元ファイルの名称に「.txt」付与されて保存されます。
    -               ディレクトリは予め作成しておいてください。
    - year        : ログには年号が記録されていないため年号(西暦)を数字で入れてください
    - compressed  : ファイルが圧縮(gzip)されている場合に指定してください。
    - export-type : TSV or JSON or ORIG
    -               TSVはカラムの区切りをTabで出力します。
    -　　　　　　　　　　　　　JSONは行ごとにJSON形式で出力されます。
    -               ORIGはgrepし易いような形式で出力します。

