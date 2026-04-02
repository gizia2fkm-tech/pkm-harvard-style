<?xml version="1.0" encoding="utf-8"?>
<style xmlns="http://purl.org/net/xbiblio/csl" version="1.0">
  <info>
    <title>Harvard Custom Single Quote Final</title>
    <id>http://www.mendeley.com/styles/harvard-custom-single-quote-final</id>
    <category citation-format="author-date"/>
    <updated>2026-04-02T00:00:00+00:00</updated>
  </info>

  <macro name="author">
    <names variable="author">
      <name name-as-sort-order="all" initialize-with=". " delimiter=", "/>
    </names>
  </macro>

  <macro name="issued">
    <date variable="issued">
      <date-part name="year"/>
    </date>
  </macro>

  <citation>
    <layout prefix="(" suffix=")" delimiter="; ">
      <text macro="author"/>
      <text macro="issued" prefix=", "/>
    </layout>
  </citation>

  <bibliography hanging-indent="true">
    <layout suffix=".">
      <text macro="author"/>
      <text macro="issued" prefix=" (" suffix=")"/>
      <text variable="title" prefix=" '" suffix="'"/>
      <text variable="container-title" font-style="italic" prefix=", "/>
      <text variable="volume" prefix=", "/>
      <text variable="issue" prefix="(" suffix=")"/>
      <text variable="page" prefix=", pp. "/>
    </layout>
  </bibliography>
</style>
