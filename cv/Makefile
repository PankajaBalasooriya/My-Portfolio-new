# Builds cv.pdf and publishes it to ../public/cv.pdf, which the site serves
# at /cv.pdf. Keep that filename fixed — see src/lib/cv.ts.
NAME = cv
PUBLIC = ../public/$(NAME).pdf

all: publish

$(NAME).pdf: $(NAME).tex citations.bib
	latexmk -pdf -interaction=nonstopmode $(NAME).tex

publish: $(NAME).pdf
	cp $(NAME).pdf $(PUBLIC)

clean:
	latexmk -c
	rm -f $(NAME).bbl $(NAME).run.xml

distclean: clean
	rm -f $(NAME).pdf

.PHONY: all publish clean distclean
