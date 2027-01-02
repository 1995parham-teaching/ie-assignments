# Build the example with TeX Live, as a question sheet and with its answers.
LATEXMK ?= latexmk
FLAGS := -xelatex -shell-escape -halt-on-error -interaction=nonstopmode -outdir=../build

.PHONY: example clean

example:
	cd example && TEXINPUTS=..: $(LATEXMK) $(FLAGS) example.tex
	cd example && TEXINPUTS=..: $(LATEXMK) $(FLAGS) -jobname=example-answers -usepretex='\def\showanswers{}' example.tex

clean:
	rm -rf build example/_minted*
