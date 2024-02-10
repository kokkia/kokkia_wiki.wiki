# Ubuntu  

## Installation
- vs codeインストール
- vs code のLatex Workshopを拡張機能でいれる
- texliveのインストール（デフォルトで、2019が入る）
```
$ sudo apt install texlive-full
```
- ~/.latex
```
#!/usr/bin/env perl

# LaTeX
$latex = 'platex -synctex=1 -halt-on-error -file-line-error %O %S';
$max_repeat = 5;

# BibTeX
$bibtex = 'pbibtex %O %S';
$biber = 'biber --bblencoding=utf8 -u -U --output_safechars %O %S';

# index
$makeindex = 'mendex %O -o %D %S';

# DVI / PDF
$dvipdf = 'dvipdfmx %O -o %D %S';
$pdf_mode = 3;

# preview
$pvc_view_file_via_temporary = 0;
if ($^O eq 'linux') {
    $dvi_previewer = "xdg-open %S";
    $pdf_previewer = "xdg-open %S";
} elsif ($^O eq 'darwin') {
    $dvi_previewer = "open %S";
    $pdf_previewer = "open %S";
} else {
    $dvi_previewer = "start %S";
    $pdf_previewer = "start %S";
}

# clean up
$clean_full_ext = "%R.synctex.gz"

```

## Note
- Ubuntuでのtex -> PDFコマンド
```
$ uplatex hoge.tex
$ dvipdfmx hoge
```

## Reference
- https://qiita.com/rainbartown/items/d7718f12d71e688f3573 (recommended)
- https://qiita.com/sandaruh/items/3bcbebe7315da89ce81a
- https://qiita.com/ocian/items/0e679e8bf72a39ada335