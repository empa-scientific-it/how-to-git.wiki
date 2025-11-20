## Create a new term
1. Create a new Markdown file with the `.mdx` extension in `/src/content/glossary`
2. The frontmatter **must** have the following keys:
   - `term`: the name/key to reference this term
   - `description`: a one-line explanation of the term
3. You can also provide the *optional* keys:
   - `aliases`: a list of common names often used to refer to this term interchangeably
   - `related`: a list of terms related more or less closely to this term
4. The body of the Markdown file will be rendered in a "Read more" section of the glossary

## Use an existing term
Wherever you want to reference an existing glossary term, use the syntax `:term[<name>]`, where `<name>` must be replaced with the actual term.

Example: `:term[repository]` will automatically link to `/glossary#repository`, if the term exists.

You can also use the syntax `:term[<name>]{label="Some alternative text"}` if you want to create a link to the glossary using different words than the term itself.