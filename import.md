The `import` keyword is used to import [[Modules]].

It has to be used at the beginning of a file (maybe after the version declaration) and can be used only one time.
To import multiple Modules separate them by a comma `,`: `import mod1, mod2`. Those modules have to exist in the same folder, in a subfolder (`import subfolder.moduleToImport`). If a file is a collection of modules, import all those modules using `import modColl.*`. To import only a specific (sub-)module use `import modColl.modToImport` or `import someMod.subModToImport`.

### examples

    import
        AppleModule,
        stuff.fruitsColl.OrangeModule,
        stuff.someFolder.*,
        carModule.*
