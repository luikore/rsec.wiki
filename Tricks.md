## Functional

Don't bother to make a "Functor" class, ruby 1.9 has better things.

    plus = :+.to_proc
    plus.(1, 1) #=> 2
    plus.call 1, 1 #=> 2
    plus[1,1] #=> shit, still 2

Any ruby method with a proc param accepts "Functor"s as a param

    [1,2,3,4,5].inject &:+ #=> think about "fold (+)" in haskell

To get the element wrapped in sequence array, just use @map &:first@

    p = seq('(', /\w+/, ')')
    p.parse "(xyz)" #=> ["(", "xyz", ")"]
    p.map(&:first).parse "(xyz)" #=> "xyz"</code></pre>

Proc#curry is fancy !

    plus = :+.to_proc.curry
    plus4 = plus[4]
    [1,3,4].map &plus4 #=> [5, 7, 8]

## Pattern matching

Sequence parser's results are arrays, so you can use pattern matching to process them.

    svo = /\w+/.join(' ').even
    svo.map do |(s, v, o)|  # note the braket around splats the elements into s, v, o
      {s: s, v: v, o: o}
    end
    svo.parse 'I eat chicken' #=> {:s => 'I', :v => 'eat', :o => 'chicken'}

## Caching, or say, memoizing

rsec doesn't cache parsing results usually, But you can still make a parser cachable:

    parser.cached

Then whenever it is called at the position, it will cache parsing result on that point. (Very useful for heavy parsers)

If apply cached to recursive Or parsers, then it becames a packrat parser!

To understand caching better, see also

[http://scg.unibe.ch/download/cc/11PEGs.pdf]

## Avoiding caching

For example, the following rule is slow:

    multitive = seq_(additive, '*', lazy{multitive}) | additive

It is better when with packrat parsing (cached), I find it much faster than treetop generated code:

    multitive = seq_(additive, '*', lazy{multitive}) | additive).cached

It is even better when turned into non-recursive rule:

    multitive = additive.join symbol('*')

## Defining a method for the node

*Example*:

    binary_parser = (/[01]/.r ** 1).map do |node|
      def node.sum
        map(&:to_i).inject(&:+)
      end
      node
    end
    parse_result = binary_parser.parse '010111110011101'
    puts parse_result
    puts parse_result.sum

## Polluting String and Regexp classes

To use `String#magica!` instead of `String#r`:

    module Rsec
      TO_PARSER_METHOD = :magica!
    end
    require 'rsec'
