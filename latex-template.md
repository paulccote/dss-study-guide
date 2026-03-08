# LaTeX Template for DSS Study Guides

Use this preamble as the starting point. Adjust the code listing language and colors as needed.

```latex
\documentclass[11pt]{article}

% ── Packages ──────────────────────────────────────────────────────────────────
\usepackage[margin=1in]{geometry}
\usepackage{amsmath,amssymb}
\usepackage{listings}
\usepackage{xcolor}
\usepackage{hyperref}
\usepackage{enumitem}
\usepackage{fancyhdr}
\usepackage{booktabs}

% ── Page style ────────────────────────────────────────────────────────────────
\pagestyle{fancy}
\fancyhf{}
\fancyhead[L]{\small <TITLE> --- Study Guide}
\fancyhead[R]{\small\thepage}
\renewcommand{\headrulewidth}{0.4pt}

% ── Hyperref config ───────────────────────────────────────────────────────────
\hypersetup{
  colorlinks=true,
  linkcolor=blue!60!black,
  urlcolor=blue!60!black,
  pdftitle={<TITLE> -- Study Guide},
  pdfauthor={Study Guide}
}

% ── Code listing style ───────────────────────────────────────────────────────
% Adjust language= to match source material (R, Python, Java, C++, etc.)
\definecolor{codebg}{gray}{0.95}
\definecolor{codegreen}{rgb}{0.0,0.5,0.0}
\definecolor{codepurple}{rgb}{0.5,0.0,0.5}
\definecolor{codegray}{rgb}{0.4,0.4,0.4}

\lstdefinestyle{codestyle}{
  language=<LANGUAGE>,
  backgroundcolor=\color{codebg},
  basicstyle=\ttfamily\small,
  keywordstyle=\color{codepurple}\bfseries,
  stringstyle=\color{codegreen},
  commentstyle=\color{codegray}\itshape,
  numbers=left,
  numberstyle=\tiny\color{codegray},
  numbersep=6pt,
  frame=single,
  rulecolor=\color{black!20},
  breaklines=true,
  showstringspaces=false,
  tabsize=2,
  xleftmargin=1.5em,
  framexleftmargin=1em
}
\lstset{style=codestyle}

% ── Title ─────────────────────────────────────────────────────────────────────
\title{\textbf{<TITLE>}\\[4pt]
       \large Study Guide}
\author{}
\date{}

\begin{document}
\maketitle
\thispagestyle{fancy}
\tableofcontents
\newpage

% ── Sections go here ──────────────────────────────────────────────────────────
% One \section per learning block
% One \subsection per chunk within the block
% Use \begin{equation}...\end{equation} or \[ ... \] for formulas
% Use \begin{lstlisting}...\end{lstlisting} for code
% Use \begin{itemize}[nosep]...\end{itemize} for compact lists

\end{document}
```

## Language-Specific Adjustments

### R
Add to `morekeywords`:
```
morekeywords={lm,summary,predict,confint,anova,data.frame,c,seq,rep,
  mean,var,sd,cor,coef,resid,fitted,function,return,TRUE,FALSE,NULL,NA}
```
Add literate for assignment arrow:
```
literate={<-}{{$\leftarrow$}}2 {~}{{$\sim$}}1
```

### Python
Add to `morekeywords`:
```
morekeywords={self,True,False,None,with,as,yield,async,await,
  import,from,class,def,return,lambda,print}
```

### JavaScript/TypeScript
```
language=JavaScript
morekeywords={const,let,async,await,export,import,from,default,
  undefined,null,true,false,typeof,instanceof}
```

### No code (pure math/theory)
Omit the `listings` package and code style entirely. Add instead:
```latex
\usepackage{amsthm}
\newtheorem{theorem}{Theorem}[section]
\newtheorem{definition}{Definition}[section]
\newtheorem{lemma}{Lemma}[section]
```

## Quick Reference Table Template

If the guide contains formulas, add a quick-reference table at the end:

```latex
\newpage
\section*{Quick Reference}

\begin{center}
\renewcommand{\arraystretch}{1.4}
\begin{tabular}{@{}lll@{}}
\toprule
\textbf{Quantity} & \textbf{Formula} & \textbf{Code / Notes} \\
\midrule
Name & $formula$ & \texttt{code()} \\
\bottomrule
\end{tabular}
\end{center}
```
