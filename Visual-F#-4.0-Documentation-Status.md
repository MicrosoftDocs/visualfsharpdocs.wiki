# Visual F# 4.0 Documentation Plan

What needs to be written to document Visual F# 4.0?

## Lists of Changes in Visual F# 4.0
* [Change Log](https://github.com/Microsoft/visualfsharp/blob/master/CHANGELOG.md)
* [Status Wiki](https://github.com/Microsoft/visualfsharp/wiki/F%23-4.0-Status)
* [Specs](https://github.com/fsharp/FSharpLangDesign/tree/master/FSharp-4.0)

## Miscillaneous Changes
Status | Change | Pages to Create + Change | Assigned To
--- | --- | --- | ---
Not started | Cross-platform, cross-.NET type providers | TBD | TBD
Not started | .NET Core-specific F# documentation | TBD | TBD
Not started | Make "Visual F# 4.0" show up in all the right places on MSDN version pickers, etc. | TBD | TBD


## Language Changes
Status | Change | Change Issue (visualfsharp) | Pages to Create + Change | Assigned To
--- | --- | --- | --- | --- 
Not started | Slicing support for lists | [Link](https://visualfsharp.codeplex.com/SourceControl/changeset/83106bf0f7d1984b8a52c4d2219f68faaba1693d) | TBD | TBD 
Not started | `printfn` units of measure | [Link](https://github.com/fsharp/FSharpLangDesign/blob/master/FSharp-4.0/PrintfUnitsOfMeasureDesignAndSpec.md) | TBD | TBD
Not started | Extension property initializers | [Link](https://github.com/fsharp/FSharpLangDesign/blob/master/FSharp-4.0/ExtensionPropertyInitializersDesignAndSpec.md) | TBD | TBD
Not started | Non-null provided types | [Link](https://github.com/fsharp/FSharpLangDesign/blob/master/FSharp-4.0/NonNullProvidedTypesDesignAndSpec.md) | TBD | TBD
Not started | Class names as functions | [Link](https://github.com/fsharp/FSharpLangDesign/blob/master/FSharp-4.0/ClassNamesAsFunctionsDesignAndSpec.md) | TBD | TBD
Not started | Static parameters for provided methods | [Link](https://github.com/fsharp/FSharpLangDesign/blob/master/FSharp-4.0/StaticMethodArgumentsDesignAndSpec.md) | TBD | TBD
Not started | Allow use of `FSharp.*` | [Link](https://github.com/fsharp/FSharpLangDesign/blob/master/FSharp-4.0/MicrosoftOptionalDesignAndSpec.md) | TBD | TBD
Not started | Inherit from multiple interface instantiations | [Link](https://github.com/fsharp/FSharpLangDesign/blob/master/FSharp-4.0/MultiInterfaceInstantiationDesignAndSpec.md) | TBD | TBD
Not started | Implicit quotation of arg expressions | [Link](https://github.com/fsharp/FSharpLangDesign/blob/master/FSharp-4.0/AutoQuotationDesignAndSpec.md) | TBD | TBD
Not started | Extended `#if` grammar | [Link](https://github.com/fsharp/FSharpLangDesign/blob/master/FSharp-4.0/ExtendedIfGrammarDesignAndSpec.md) | TBD | TBD
Not started | Automatically convert captured mutable locals into refs | [Link](https://fslang.uservoice.com/forums/245727-f-language/suggestions/6449416-automatically-convert-captured-mutable-locals-into) | TBD | TBD
Not started | Rational exponents for units | [Link](https://fslang.uservoice.com/forums/245727-f-language/suggestions/6236793-allow-rational-units) | TBD | TBD
Not started | Efficient, non-structural equality/comparison operators  | [Link](https://fslang.uservoice.com/forums/245727-f-language/suggestions/6098490-add-a-module-of-efficient-non-structural-equality) | TBD | TBD
Not started | Support for multiple properties in `StructuredFormatDisplayAttribute`  | [Link](https://github.com/Microsoft/visualfsharp/pull/251) | TBD | TBD
Not started | Support for consuming high-rank (>4) arrays  | - | TBD | TBD
 

## API Changes
Status | Change | Change Issue (visualfsharp) | Pages to Create + Change | Assigned To
--- | --- | --- | --- | --- 
Not started | Array.chunkBySize | [Link](https://github.com/Microsoft/visualfsharp/pull/261) | TBD | TBD 
Not started | List.chunkBySize | [Link](https://github.com/Microsoft/visualfsharp/pull/261) | TBD | TBD 
Not started | Seq.chunkBySize | [Link](https://github.com/Microsoft/visualfsharp/pull/261) | TBD | TBD 
Not started | Array.compareWith | [Link](https://github.com/Microsoft/visualfsharp/commit/befea5b6c8182ba054831a6155a101df97e70c27) | TBD | TBD 
Not started | List.compareWith | [Link](https://github.com/Microsoft/visualfsharp/commit/befea5b6c8182ba054831a6155a101df97e70c27) | TBD | TBD 
Not started | Array.contains | [Link](https://github.com/Microsoft/visualfsharp/commit/e8ac90ab9f0aba2ce235c75e6327830577c6d95b) | TBD | TBD 
Not started | List.contains | [Link](https://github.com/Microsoft/visualfsharp/commit/e8ac90ab9f0aba2ce235c75e6327830577c6d95b) | TBD | TBD
Not started | Seq.contains | [Link](https://github.com/Microsoft/visualfsharp/commit/e8ac90ab9f0aba2ce235c75e6327830577c6d95b) | TBD | TBD 
Not started | Array.countBy | [Link](https://github.com/Microsoft/visualfsharp/commit/321dcde0fd686491d07d03f96d770d07a57f40cf) | TBD | TBD 
Not started | List.countBy | [Link](https://github.com/Microsoft/visualfsharp/commit/321dcde0fd686491d07d03f96d770d07a57f40cf) | TBD | TBD 
Not started | Array.distinct | [Link](https://github.com/Microsoft/visualfsharp/commit/bd6ac78c1378d5f565b86691f1e54f99e7339b4b) | TBD | TBD 
Not started | List.distinct | [Link](https://github.com/Microsoft/visualfsharp/commit/bd6ac78c1378d5f565b86691f1e54f99e7339b4b) | TBD | TBD 
Not started | Array.distinctBy | [Link](https://github.com/Microsoft/visualfsharp/commit/bd6ac78c1378d5f565b86691f1e54f99e7339b4b) | TBD | TBD 
Not started | List.distinctBy | [Link](https://github.com/Microsoft/visualfsharp/commit/bd6ac78c1378d5f565b86691f1e54f99e7339b4b) | TBD | TBD 
Not started | Array.exactlyOne | [Link](https://github.com/Microsoft/visualfsharp/commit/cc2834df2244bf973d9c60eb1977809f141ac621) | TBD | TBD
Not started | List.exactlyOne | [Link](https://github.com/Microsoft/visualfsharp/commit/cc2834df2244bf973d9c60eb1977809f141ac621) | TBD | TBD
Not started | Array.except | [Link](https://github.com/Microsoft/visualfsharp/pull/253) | TBD | TBD 
Not started | List.except | [Link](https://github.com/Microsoft/visualfsharp/pull/253) | TBD | TBD 
Not started | Seq.except | [Link](https://github.com/Microsoft/visualfsharp/pull/253) | TBD | TBD 
Not started | Array.findBack | [Link](https://github.com/Microsoft/visualfsharp/commit/4b52be7812360e6f562238d3c0e06576513dbeb9) | TBD | TBD 
Not started | List.findBack | [Link](https://github.com/Microsoft/visualfsharp/commit/4b52be7812360e6f562238d3c0e06576513dbeb9) | TBD | TBD 
Not started | Seq.findBack | [Link](https://github.com/Microsoft/visualfsharp/commit/4b52be7812360e6f562238d3c0e06576513dbeb9) | TBD | TBD 
Not started | Array.findIndexBack | [Link](https://github.com/Microsoft/visualfsharp/commit/4b52be7812360e6f562238d3c0e06576513dbeb9) | TBD | TBD 
Not started | List.findIndexBack | [Link](https://github.com/Microsoft/visualfsharp/commit/4b52be7812360e6f562238d3c0e06576513dbeb9) | TBD | TBD 
Not started | Seq.findIndexBack | [Link](https://github.com/Microsoft/visualfsharp/commit/4b52be7812360e6f562238d3c0e06576513dbeb9) | TBD | TBD 
Not started | Array.tryFindBack | [Link](https://github.com/Microsoft/visualfsharp/commit/4b52be7812360e6f562238d3c0e06576513dbeb9) | TBD | TBD 
Not started | List.tryFindBack | [Link](https://github.com/Microsoft/visualfsharp/commit/4b52be7812360e6f562238d3c0e06576513dbeb9) | TBD | TBD 
Not started | Seq.tryFindBack | [Link](https://github.com/Microsoft/visualfsharp/commit/4b52be7812360e6f562238d3c0e06576513dbeb9) | TBD | TBD 
Not started | Array.tryFindIndexBack | [Link](https://github.com/Microsoft/visualfsharp/commit/4b52be7812360e6f562238d3c0e06576513dbeb9) | TBD | TBD 
Not started | List.tryFindIndexBack | [Link](https://github.com/Microsoft/visualfsharp/commit/4b52be7812360e6f562238d3c0e06576513dbeb9) | TBD | TBD 
Not started | Seq.tryFindIndexBack | [Link](https://github.com/Microsoft/visualfsharp/commit/4b52be7812360e6f562238d3c0e06576513dbeb9) | TBD | TBD 
Not started | Seq.fold2 | [Link](https://github.com/Microsoft/visualfsharp/commit/15f04de4e08ec8484938b3a853063cd0ab04e9fc) | TBD | TBD 
Not started | Seq.foldBack | [Link](https://github.com/Microsoft/visualfsharp/commit/91c644d26c6a82e8d10d93f345be891738070c8c) | TBD | TBD 
Not started | Seq.foldBack2 | [Link](https://github.com/Microsoft/visualfsharp/commit/91c644d26c6a82e8d10d93f345be891738070c8c) | TBD | TBD 
Not started | Array.groupBy | [Link](https://github.com/Microsoft/visualfsharp/commit/dc83c2c0d32f81731f87bd3b6970843c625ee9cb) | TBD | TBD 
Not started | List.groupBy | [Link](https://github.com/Microsoft/visualfsharp/commit/dc83c2c0d32f81731f87bd3b6970843c625ee9cb) | TBD | TBD 
Not started | Array.head | [Link](https://github.com/Microsoft/visualfsharp/commit/f197816d535ccc8608118b00e2cbb1c48d9c387f) | TBD | TBD 
Not started | Array.indexed | [Link](https://github.com/Microsoft/visualfsharp/commit/9ceff4c86f830234348447a70577b5c6323ad9bb) | TBD | TBD 
Not started | List.indexed | [Link](https://github.com/Microsoft/visualfsharp/commit/9ceff4c86f830234348447a70577b5c6323ad9bb) | TBD | TBD 
Not started | Seq.indexed | [Link](https://github.com/Microsoft/visualfsharp/commit/9ceff4c86f830234348447a70577b5c6323ad9bb) | TBD | TBD 
Not started | Array.item | [Link](https://github.com/Microsoft/visualfsharp/commit/f028ee4a27b8e0d03b03d3e85caf6a94d8a350a9) | TBD | TBD 
Not started | List.item | [Link](https://github.com/Microsoft/visualfsharp/commit/f028ee4a27b8e0d03b03d3e85caf6a94d8a350a9) | TBD | TBD 
Not started | Seq.item | [Link](https://github.com/Microsoft/visualfsharp/commit/f028ee4a27b8e0d03b03d3e85caf6a94d8a350a9) | TBD | TBD 
Not started | Seq.iteri2 | [Link](https://github.com/Microsoft/visualfsharp/commit/d7bcad775cebd660f433c20acdebdd0a6428e635) | TBD | TBD 
Not started | Array.last | [Link](https://github.com/Microsoft/visualfsharp/commit/70146cf9d6f225504553c342ca782724ea27f023) | TBD | TBD 
Not started | List.last | [Link](https://github.com/Microsoft/visualfsharp/commit/70146cf9d6f225504553c342ca782724ea27f023) | TBD | TBD 
Not started | Array.map3 | [Link](https://github.com/Microsoft/visualfsharp/commit/e36641b5c6fbf9b711d45170eba893afbc9d8721) | TBD | TBD 
Not started | Seq.map3 | [Link](https://github.com/Microsoft/visualfsharp/commit/e36641b5c6fbf9b711d45170eba893afbc9d8721) | TBD | TBD 
Not started | Array.mapFold | [Link](https://github.com/Microsoft/visualfsharp/commit/45d622c1239d7d0a0638346975f48267eb19f203) | TBD | TBD 
Not started | List.mapFold | [Link](https://github.com/Microsoft/visualfsharp/commit/45d622c1239d7d0a0638346975f48267eb19f203) | TBD | TBD 
Not started | Seq.mapFold | [Link](https://github.com/Microsoft/visualfsharp/commit/45d622c1239d7d0a0638346975f48267eb19f203) | TBD | TBD 
Not started | Array.mapFoldBack | [Link](https://github.com/Microsoft/visualfsharp/commit/45d622c1239d7d0a0638346975f48267eb19f203) | TBD | TBD 
Not started | List.mapFoldBack | [Link](https://github.com/Microsoft/visualfsharp/commit/45d622c1239d7d0a0638346975f48267eb19f203) | TBD | TBD 
Not started | Seq.mapFoldBack | [Link](https://github.com/Microsoft/visualfsharp/commit/45d622c1239d7d0a0638346975f48267eb19f203) | TBD | TBD 
Not started | Seq.mapi2 | [Link](https://github.com/Microsoft/visualfsharp/commit/3a27cd8207bbc22be275ca54dec586b62d1c46d2) | TBD | TBD 
Not started | Array.pairwise | [Link](https://github.com/Microsoft/visualfsharp/commit/b9541ad7030037d46d7846d37a32ed7903d2357e) | TBD | TBD 
Not started | List.pairwise | [Link](https://github.com/Microsoft/visualfsharp/commit/b9541ad7030037d46d7846d37a32ed7903d2357e) | TBD | TBD
Not started | Seq.permute | [Link](https://github.com/Microsoft/visualfsharp/commit/a0f64602ced7ebcfe4970a69ba61e81f4dfeff8a) | TBD | TBD
Not started | Seq.reduceBack | [Link](https://github.com/Microsoft/visualfsharp/commit/366777f04cb9a4387934911ea2e459a65a09ef53) | TBD | TBD
Not started | Array.replicate | [Link](https://github.com/Microsoft/visualfsharp/commit/173d833660767fd24d523d09f317179cc3c3f4b9) | TBD | TBD
Not started | Seq.replicate | [Link](https://github.com/Microsoft/visualfsharp/commit/173d833660767fd24d523d09f317179cc3c3f4b9) | TBD | TBD
Not started | Seq.rev | [Link](https://github.com/Microsoft/visualfsharp/commit/da29df584ffe0c396a2fe5aee7d9c036bb5abc4e) | TBD | TBD
Not started | Seq.scanBack | [Link](https://github.com/Microsoft/visualfsharp/commit/df72269215be7f3a6d36fb4644e9428a80713baa) | TBD | TBD
Not started | Array.singleton | [Link](https://github.com/Microsoft/visualfsharp/commit/0e57aa3c3c6e174464a3b444c280ebb3151388d3) | TBD | TBD
Not started | List.singleton | [Link](https://github.com/Microsoft/visualfsharp/commit/0e57aa3c3c6e174464a3b444c280ebb3151388d3) | TBD | TBD
Not started | Array.skip | [Link](https://github.com/Microsoft/visualfsharp/commit/627c016b8c7e57a875bc90f103468085632f286c) | TBD | TBD
Not started | List.skip | [Link](https://github.com/Microsoft/visualfsharp/commit/627c016b8c7e57a875bc90f103468085632f286c) | TBD | TBD
Not started | Array.skipWhile | [Link](https://github.com/Microsoft/visualfsharp/commit/627c016b8c7e57a875bc90f103468085632f286c) | TBD | TBD
Not started | List.skipWhile | [Link](https://github.com/Microsoft/visualfsharp/commit/627c016b8c7e57a875bc90f103468085632f286c) | TBD | TBD
Not started | Array.sortByDescending | [Link](https://github.com/Microsoft/visualfsharp/commit/b446e2c4fb69edbd4714460568e767e89f54c8ca) | TBD | TBD
Not started | List.sortByDescending | [Link](https://github.com/Microsoft/visualfsharp/commit/b446e2c4fb69edbd4714460568e767e89f54c8ca) | TBD | TBD
Not started | Seq.sortByDescending | [Link](https://github.com/Microsoft/visualfsharp/commit/b446e2c4fb69edbd4714460568e767e89f54c8ca) | TBD | TBD
Not started | Array.sortDescending | [Link](https://github.com/Microsoft/visualfsharp/commit/b446e2c4fb69edbd4714460568e767e89f54c8ca) | TBD | TBD
Not started | List.sortDescending | [Link](https://github.com/Microsoft/visualfsharp/commit/b446e2c4fb69edbd4714460568e767e89f54c8ca) | TBD | TBD
Not started | Seq.sortDescending | [Link](https://github.com/Microsoft/visualfsharp/commit/b446e2c4fb69edbd4714460568e767e89f54c8ca) | TBD | TBD
Not started | Seq.sortWith | [Link](https://github.com/Microsoft/visualfsharp/commit/6ae5c70b187243a6b655109a53ca87775aac79a7) | TBD | TBD
Not started | Array.splitAt | [Link](https://github.com/Microsoft/visualfsharp/commit/1fc647986f79d20f58978b3980e2da5a1e9b8a7d) | TBD | TBD
Not started | List.splitAt | [Link](https://github.com/Microsoft/visualfsharp/commit/1fc647986f79d20f58978b3980e2da5a1e9b8a7d) | TBD | TBD
Not started | Array.splitInto | - | TBD | TBD
Not started | List.splitInto | - | TBD | TBD
Not started | Seq.splitInto | - | TBD | TBD
Not started | Array.tail | [Link](https://github.com/Microsoft/visualfsharp/commit/2d72eea64fab3417dbbd18cb5f465510c2847eb4) | TBD | TBD
Not started | Seq.tail | [Link](https://github.com/Microsoft/visualfsharp/commit/2d72eea64fab3417dbbd18cb5f465510c2847eb4) | TBD | TBD
Not started | Array.take | [Link](https://github.com/Microsoft/visualfsharp/commit/c80c8f079376d9498447faf2b35fc386c303dca0) | TBD | TBD
Not started | List.take | [Link](https://github.com/Microsoft/visualfsharp/commit/c80c8f079376d9498447faf2b35fc386c303dca0) | TBD | TBD
Not started | Array.takeWhile | [Link](https://github.com/Microsoft/visualfsharp/commit/c80c8f079376d9498447faf2b35fc386c303dca0) | TBD | TBD
Not started | List.takeWhile | [Link](https://github.com/Microsoft/visualfsharp/commit/c80c8f079376d9498447faf2b35fc386c303dca0) | TBD | TBD
Not started | Array.truncate | [Link](https://github.com/Microsoft/visualfsharp/commit/5f206976c42024100f0653be5d8a22584a569961) | TBD | TBD
Not started | List.truncate | [Link](https://github.com/Microsoft/visualfsharp/commit/5f206976c42024100f0653be5d8a22584a569961) | TBD | TBD
Not started | Array.tryHead | [Link](https://github.com/Microsoft/visualfsharp/commit/b10392dc16593bf9286583e2a87217d18fa18b8a) | TBD | TBD
Not started | List.tryHead | [Link](https://github.com/Microsoft/visualfsharp/commit/b10392dc16593bf9286583e2a87217d18fa18b8a) | TBD | TBD
Not started | Seq.tryHead | [Link](https://github.com/Microsoft/visualfsharp/commit/b10392dc16593bf9286583e2a87217d18fa18b8a) | TBD | TBD
Not started | Array.tryItem | [Link](https://github.com/Microsoft/visualfsharp/commit/959cbdc81bfb08fc3210bfb92f4dfa0fb2504788) | TBD | TBD
Not started | List.tryItem | [Link](https://github.com/Microsoft/visualfsharp/commit/959cbdc81bfb08fc3210bfb92f4dfa0fb2504788) | TBD | TBD
Not started | Seq.tryItem | [Link](https://github.com/Microsoft/visualfsharp/commit/959cbdc81bfb08fc3210bfb92f4dfa0fb2504788) | TBD | TBD
Not started | Array.tryLast | [Link](https://github.com/Microsoft/visualfsharp/commit/8407ad92b1ebfc3d237338fdad0d44f8be78b273) | TBD | TBD
Not started | Array.tryLast | [Link](https://github.com/Microsoft/visualfsharp/commit/8407ad92b1ebfc3d237338fdad0d44f8be78b273) | TBD | TBD
Not started | Array.tryLast | [Link](https://github.com/Microsoft/visualfsharp/commit/8407ad92b1ebfc3d237338fdad0d44f8be78b273) | TBD | TBD
Not started | Array.unfold | [Link](https://github.com/Microsoft/visualfsharp/commit/1d6fff28e0729ad787aacfa8e1789bd0150ca610) | TBD | TBD
Not started | List.unfold | [Link](https://github.com/Microsoft/visualfsharp/commit/1d6fff28e0729ad787aacfa8e1789bd0150ca610) | TBD | TBD
Not started | Array.where | [Link](https://github.com/Microsoft/visualfsharp/commit/0fd67dbc1e7d6721a5ec60b72d3d7c37637622fe) | TBD | TBD
Not started | List.where | [Link](https://github.com/Microsoft/visualfsharp/commit/0fd67dbc1e7d6721a5ec60b72d3d7c37637622fe) | TBD | TBD
Not started | Array.windowed | [Link](https://github.com/Microsoft/visualfsharp/commit/b1485299763ecb14c6099a0006c42d1cc49ef414) | TBD | TBD
Not started | List.windowed | [Link](https://github.com/Microsoft/visualfsharp/commit/b1485299763ecb14c6099a0006c42d1cc49ef414) | TBD | TBD
Not started | Option.filter | [Link](https://visualfsharp.codeplex.com/SourceControl/network/forks/marten_range/visualfsharp/contribution/7255) | TBD | TBD
Not started | Option.toObj | [Link](https://visualfsharp.codeplex.com/SourceControl/network/forks/dsyme/cleanup/contribution/7672) | TBD | TBD
Not started | Option.ofObj | [Link](https://visualfsharp.codeplex.com/SourceControl/network/forks/dsyme/cleanup/contribution/7672) | TBD | TBD
Not started | Option.toNullable | [Link](https://visualfsharp.codeplex.com/SourceControl/network/forks/dsyme/cleanup/contribution/7672) | TBD | TBD
Not started | Option.ofNullable | [Link](https://visualfsharp.codeplex.com/SourceControl/network/forks/dsyme/cleanup/contribution/7672) | TBD | TBD
Not started | String.filter | [Link](https://visualfsharp.codeplex.com/SourceControl/network/forks/marten_range/visualfsharp/contribution/7255) | TBD | TBD
Not started | Checked.int8 | - | TBD | TBD
Not started | Checked.uint8 | - | TBD | TBD
Not started | Async.AwaitTask (non-generic) | [Link](https://visualfsharp.codeplex.com/SourceControl/network/forks/thinkb4coding/visualfsharp/contribution/7019) | TBD | TBD
Not started | WebClient.AsyncDownloadFile | [Link](https://visualfsharp.codeplex.com/SourceControl/network/forks/mexx24/visualfsharp/contribution/7566) | TBD | TBD
Not started | WebClient.AsyncDownloadData | [Link](https://visualfsharp.codeplex.com/SourceControl/network/forks/mexx24/visualfsharp/contribution/7566) | TBD | TBD
Not started | tryUnbox | [Link](https://visualfsharp.codeplex.com/SourceControl/network/forks/dsyme/cleanup/contribution/7672) | TBD | TBD
Not started | isNull | [Link](https://visualfsharp.codeplex.com/SourceControl/network/forks/dsyme/cleanup/contribution/7672) | TBD | TBD