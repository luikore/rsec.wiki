PEG stands for Parsing Expression Grammar.

    PEG         meaning	                        rsec
    ε           the empty string                parser.eof
    a           terminal (a ∈ Σ)               'a'.r
    A           non-terminal (A ∈ N)           parser
    e1 e2       sequence                        seq(e1, e2)
    e1 / e2     prioritized choice              e1 | e2
    e?          optional                        e._?
    e*          zero-or-more                    e.star
    e+          one-or-more                     e * (1..-1)
    &e          lookahead predicate             &e
    !e          negative lookahead              ^e
