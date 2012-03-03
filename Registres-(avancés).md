
Par défaut, les marqueurs ne récupèrent que les passages qui en comportent exactement une occurrence : le marqueur "papa" pointe vers tous les passages du corpus qui comportent le terme papa. Les utilisateurs qui le souhaitent peuvent cependant rédiger des marqueurs plus complexes. En effet, bien que la plupart peuvent très bien utiliser le logiciel sans y prêter attention, les marqueurs acceptent quelques "caractères spéciaux" qui les rendent plus puissants que la recherche d'une simple chaîne de caractères. La syntaxe empruntée est celle des expressions régulières POSIX. Les principales utilisations sont les troncatures (^ $ ?).

## Exemples

*    isme$ permet de rapatrier tous les mots terminant par isme (donc, pour faire vite, toutes les idéologies).
 *   ^travaill correspond à toutes les formes conjuguées du verbe travailler.
  *  agents? identifie le mot agent, au pluriel, comme ou singulier.
   * fédérat(eur|rice) permet de trouver fédérateur, fédératrice. [transmis par Aurélien Bénel]

Lorsqu'un de ces "caractères spéciaux" est employé, le marqueur recherché n'est plus la stricte chaîne de caractères mais une expression générique : l'expression ne doit plus alors correspondre strictement au mot, mais peu également être une partie de celui-ci. Ceci peut correspondre à ce que cherche l'utilisateur. À proprement parler, il s'agit d'ailleurs d'une fonctionnalité, qui permet par exemple de rassembler toutes les formes conjuguées d'un même verbe. Mais, comme l'illustrent les exemples suivants, l'expression peut se révéler plus gourmande que prévu.

## Exemples

 *   agents? identifie non seulement le mot agent, au pluriel, comme ou singulier mais également la forme partagent.
  *  fédérat(eur|rice) permet de trouver fédérateur, fédératrice, mais également leurs pluriels.
   * si enseignements? se substitue aux marqueurs enseignement et enseignements, le nouveau marqueur rapatrie également le renseignement et les renseignements (ce qui n'est sans doute pas ce que l'utilisateur désire). [transmis par Sabine Mas]
    * De la même manière, ^papa ou papas? rapatrie évidement les passages qui mentionnent un papa ou plusieurs papas mais également les passages comprenant des paparazzi.

Pour éviter un comportement trop "gourmand", il suffit de borner l'expression (^agents?$, ^enseignements?...). Dans des cas comme ceux-ci, il est cependant légitime de se questionner sur l'opportunité de recourrir à une expression. Les deux marqueurs de départ (formes du masculin/féminin ou du singulier/pluriel) présentent sans doute une solution simple et fiable.

Au lu de ces lignes, on réalise que les expressions génériques doivent toujours être manipulées avec soin et testées afin de s'assurer qu'elles ne produisent pas des artefacts non désirés. 