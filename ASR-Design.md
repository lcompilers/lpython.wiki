# Abstract Semantic Representation (ASR) Design

# Quick History and Motivation

The LFortran compiler was initially designed using AST (Abstract Syntax Tree) and annotating the tree with types and a symbol table. Then the AST + annotations were lowered to LLVM. The semantic analysis code that took AST and appended type annotations and symbol table, together with lowering to LLVM was very complicated, because it was not clear what exactly the output of the semantic analysis should be, and if a bug is in the AST+annotations lowering stage, or in the semantic analysis itself (or both). The code was getting complex and hard to develop. We searched for a solution and came up with an intermediate representation that we call ASR (Abstract Semantic Representation). The semantic analysis takes AST and returns ASR. The LLVM backend takes ASR and creates LLVM. Adding ASR to LFortran cleaned up the code and set firm boundaries what the input and output of each stage of the compiler is.

The previous paragraph is the basic motivation for ASR, but there is still a lot of freedom left in the details how the ASR should look like. This document systematically discusses the ASR design, and provides documentation how to modify it or add to it as the needs of LCompilers evolve.

# Links

Here are some older relevant documents for reference:

* https://gitlab.com/lfortran/lfortran/-/wikis/design
* https://gitlab.com/lfortran/lfortran/-/wikis/FAQ
* https://gitlab.com/lfortran/lfortran/-/wikis/Intrinsic-Functions
* https://gitlab.com/lfortran/lfortran/-/wikis/Implementation%20Status%20of%20Intrinsic%20Functions
* https://gitlab.com/lfortran/lfortran/-/wikis/Platform%20Calling%20Conventions%20and%20ABI
* https://gitlab.com/lfortran/lfortran/-/wikis/Design%20of%20Error%20Messages
* https://github.com/lcompilers/lpython/blob/245eb5c2937ab571ef7426622f65f6e5533203f5/src/libasr/ASR.asdl
* https://github.com/lfortran/lfortran/blob/f80500797f927e88b531e9f8ca5436fca81931d7/grammar/AST.asdl
* https://github.com/lfortran/lfortran/blob/f80500797f927e88b531e9f8ca5436fca81931d7/doc/src/design.md
* https://github.com/lfortran/lfortran/blob/f80500797f927e88b531e9f8ca5436fca81931d7/doc/src/developer_tutorial.ipynb
* https://github.com/lfortran/lfortran/blob/f80500797f927e88b531e9f8ca5436fca81931d7/doc/src/ast_and_asr.ipynb