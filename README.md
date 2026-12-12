# WordTracker (Binary Search Tree)

A Java command-line tool that reads text files and indexes every unique word in a binary search tree, with the files and line numbers where it appears and how often. Results are saved between runs, so several files can be merged into one index.

SAIT Software Development team assignment (data structures, Aug 2025). Teammates' GitHub handles: alhajalaa, mehtabdevelops.

## What I built

- **Generic binary search tree:** `BSTree<E extends Comparable<? super E>>` and `BSTreeNode` with add, search, contains, size, height, removeMin and removeMax.
- **Iterators:** in-order, pre-order and post-order traversal.
- **Word data model:** `WordData`, which keeps each word's files, line numbers and count.
- **Command-line app:** worked on `WordTracker` with teammates (report flags, saving the index between runs), and packaged the runnable JAR.

## Sample output

```text
$ java -cp out appDomain.WordTracker res/test1.txt -po
hello (total: 2):
  test1.txt [lines: 1, 2] (freq: 2)
is (total: 1):
  test1.txt [lines: 1] (freq: 1)
kitty (total: 2):
  test1.txt [lines: 1, 2] (freq: 2)
...
```

**Tech:** Java 17, no external libraries. CI compiles the code and runs it on the sample files.

> 한국어 요약: 텍스트 파일의 단어를 직접 구현한 이진 탐색 트리에 저장하고, 단어가 나온 파일·줄 번호·횟수를 보여 주는 Java 커맨드라인 프로그램이에요. 제가 이진 탐색 트리와 순회 반복자, 단어 데이터 클래스를 만들었어요. SAIT 자료구조 팀 과제입니다.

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

## Notes

This repository is a cleaned copy of the original class repository with a fresh history. Compiled files, the JAR, Eclipse settings, saved program state and the instructor-provided unit tests were left out.
