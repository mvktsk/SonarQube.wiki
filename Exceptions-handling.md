|Rule Code|Rule Name|Handling|Example|
|-|-|-|-|
|Web:BoldAndItalicTagsCheck|Replace this \<i\> tag by \<em\>|In VirtoCommerce project the rule usually triggered when tag \<i\> incorrectly used for icons in blades. For Icons please use tag \<span\> | |
|csharpsquid:S2201|Return values from functions without side effects should not be ignored|In VirtoCommerce project usually triggered  when  the EF "Explicitly loading" feature incorrectly used. If we have an object chain as such A-> B -> C -> D to lazily load related entities, use the .Load() method on the related entity’s entry. instead of  .ToArray (). Read more https://docs.microsoft.com/en-us/ef/ef6/querying/related-data#explicitly-loading https://stackoverflow.com/questions/36509243/entity-framework-efficient-eager-loading-with-long-chains-of-dependent-objects/36577360#36577360| |
|Web:FieldsetWithoutLegendCheck| "\<fieldset\>" tags should contain a "\<legend\>"| Tag "\<fieldset\>" allowed to use only for grouping visible elements on blade. As a solution, use tag \<div\> where it possible.| |
|csharpsquid:S107| Function has X parameters which is greater than 7 authorized.| In most cases the module is needed to be refactored| |
|Web:ImgWithoutAltCheck| Add an "alt" attribute to this image.| | 
|typescript:S4328| Module 'src' is not listed as dependency in package.json| False positive, will be switched off|
|csharpsquid:S2583| Change this condition so that it does not always evaluate to 'false'; some subsequent code is never executed. Conditionally executed blocks should be reachable| False positive when using null coalesence. Known issue <https://github.com/SonarSource/sonar-dotnet/issues/2134> . Mark the issues in project as False positive.| http://hot-sonar.virtoway.com/project/issues?id=hei-module-integration%3Adev&issues=AWrAOrutiDBhI3PobNbQ&open=AWrAOrutiDBhI3PobNbQ|
























