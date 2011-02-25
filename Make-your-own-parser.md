**Example**( this parser accepts any character and returns a random number ):

    class RandomParser
      include Rsec
      def _parse ctx
        ctx.pos += 1
        rand
      end
    end

    p = RandomParser.new
    p.parse '5' #=> a random number

*Note*

> `ctx` is a `Rsec::ParseContext` instance, which is derived from `StringScanner`.

> Any methods of `StringScanner` is available for `ctx`.

Wait! Why bother? Feel the wrath of combinators!

    p = /./.r.map { rand }