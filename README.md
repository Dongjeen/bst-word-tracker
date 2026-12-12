# WordTracker (Binary Search Tree)

A Java command-line tool that reads text files and indexes every unique word in a binary search tree, recording which files and line numbers each word appears on and how often. Results are saved between runs, so several files can be merged into one index.

SAIT Software Development team assignment (data structures), Aug 2025.

> 한국어 요약: 텍스트 파일의 모든 단어를 직접 구현한 이진 탐색 트리에 저장하고, 단어가 나온 파일·줄 번호·횟수를 보여 주는 Java 커맨드라인 프로그램이에요. 결과를 파일로 저장해 여러 번 실행한 결과를 합칠 수 있어요. SAIT 자료구조 팀 과제입니다.

## What it shows

- A generic binary search tree (`BSTree<E extends Comparable<? super E>>`) with add, search, contains, size, height, removeMin and removeMax, plus in-order, pre-order and post-order iterators
- Word indexing by file and line number, saved with Java serialization (`repository.ser`)
- Command-line flags for three report levels and optional file output

## Run it

```bash
javac -d out $(find src -name '*.java')

java -cp out appDomain.WordTracker res/test1.txt -pf
java -cp out appDomain.WordTracker res/test3.txt -po -fresults.txt
```

| Flag | Output |
|------|--------|
| `-pf` | Words in alphabetical order with the files they appear in |
| `-pl` | Same, plus line numbers |
| `-po` | Same, plus how many times each word appears |
| `-f<file>` | Write the report to a file instead of the console |

Delete `repository.ser` to start a fresh index; otherwise new results are merged with earlier runs.

## Project layout

```text
src/utilities/        BSTreeADT and Iterator interfaces (from the assignment spec)
src/implementations/  BSTree, BSTreeNode, WordData
src/appDomain/        WordTracker (command-line app)
res/                  Sample input text files
```

## Team and my part

Team members (GitHub handles from the original repository): DongjeenHan, alhajalaa, mehtabdevelops.

My part (Dongjeen Han): implemented the binary search tree (`BSTree`, `BSTreeNode`) and its iterators, worked on `WordTracker`, packaged the runnable JAR and wrote the run instructions.

## Notes

This repository is a cleaned copy of the original class repository with a fresh history. Compiled files, the JAR, Eclipse settings, saved program state and the instructor-provided unit tests were left out.
