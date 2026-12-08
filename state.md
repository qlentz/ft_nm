# State of the project — ft_nm

Evaluated on 2026-12-08 against `subject/subject.md` (subject version 4.0), at commit e9e8ce5.
Method: static review of the code. Nothing was run. The only checks were cheap ones: `cc -fsyntax-only -Wall -Wextra -Werror` on `src/` and `libft/` (both pass with macOS clang), `make -n`, a grep of the external calls, and `git log` / `git diff` against `tests/history.csv`. I tried norminette, but its install on this machine is broken, so it did not run.

## Verdict
The mandatory part looks about 95 % done. All four target kinds are parsed: ELF 32/64-bit, little- and big-endian, objects, executables and `.so`. The output format and symbol letters follow binutils closely. Archives and extended section numbering are handled too, and every read from the mapped file is bounds-checked. Nothing in the code blocks an evaluation. What is left: run the suite on the recommended Ubuntu VM (32-bit executables and `.so` were never compared with nm), add the AI-use note that Chapter II asks for, fix the Makefile order (libft must build first), and be ready to defend the deliberate differences from nm. The bonus (-a -g -u -r -p) has not been started, even though `TODO.md` says the subject has no bonus.

## Mandatory requirements
| # | Requirement (subject §) | Status | Evidence / notes |
|---|---|---|---|
| 1 | Executable named `ft_nm` (§III) | ✅ | `Makefile:1` `NAME = ft_nm`, linked at `Makefile:30-31`. |
| 2 | Written in C, built with a Makefile (§III) | ✅ | 21 files in `src/` plus `ft_nm.h`. A syntax-only compile with `-Wall -Wextra -Werror` passes for all of them and for libft. |
| 3 | Recode `nm` with no options; with no argument, read `a.out` (§III description, `man nm`) | ✅ | `main.c:36-37` uses `DEFAULT_FILE` (`ft_nm.h:30`). Every argument is treated as a file (`main.c:40-45`). |
| 4 | x86_64 (ELF64) binaries (§III) | ✅ | Class detected in `elf_ident.c:21-30`. 64-bit layouts are in `ft_nm.h`, read field by field in `sections.c:31-40` and `symbol_read.c:15-22`. Addresses are 16 digits wide (`formatting.c:31-33`). |
| 5 | x86_32 (ELF32) binaries (§III) | ✅ | Same code path with 32-bit readers (`sections.c:42-51`, `symbol_read.c:24-31`), 8-digit width. Not yet compared on 32-bit executables and `.so` files: see row 18. |
| 6 | Object files (§III) | ✅ | An `ET_REL` file must have a section table (`section_table.c:66-75`). Common symbols print `C` with their size (`symbol_type.c:99-100`, `render.c:37-38`). |
| 7 | Shared libraries `.so` (§III) | ✅ | Like nm without `-D`, only `.symtab` is listed (`symbol_tables.c:39-60`, first `SHT_SYMTAB` only, as BFD does). A stripped `.so` prints "no symbols" with exit 0 (`render.c:72-77`). |
| 8 | Other inputs nm accepts (§III, "behave like the system nm on every other aspect") | ✅ | Executables, big-endian files (`elf_ident.c:32-41`), GNU `ar` archives with long names and skipped index members (`archive.c`, `archive_name.c:66-80`), extended numbering with `e_shnum == 0`, `SHN_XINDEX` and `SHT_SYMTAB_SHNDX` (`section_table.c:43-58`, `symbol_tables.c:19-37`, `symbol_read.c:33-41`). Thin archives are refused (`archive.c:87-88`). |
| 9 | Output order like nm (§III) | ✅ | `setlocale(LC_ALL, "")` (`main.c:35`), then a stable merge sort on `strcoll` (`sort.c:16-61`). Equal names keep their table order. |
| 10 | Offset and padding like nm (§III) | ✅ | `formatting.c:16-23`: zero-padded `%0*PRIx64` with 8 or 16 digits, and blanks instead of an address for undefined symbols (`U`, `w`, `v`). |
| 11 | Symbol letters like nm | ✅ | `classify_symbol` (`symbol_type.c:93-119`) follows binutils' `bfd_decode_symclass` order (C, w/v, U, i, W/V, u, a/A, then the section letter). `section_letter` (`:49-73`) mirrors `decode_section_type`, plus the PE section-name table (`:29-46`). `STT_FILE`/`STT_SECTION` symbols are hidden (`symbol_read.c:69-75`) and entry 0 is skipped (`render.c:55`). |
| 12 | Several files: `\nfile:\n` headers, and a header per archive member | ✅ | `main.c:42` (`ac > 2`), `render.c:15-18,70-71`, `archive.c:89-90` and `:71` (each member always gets a header, like nm). |
| 13 | Exit status like nm | ✅ | `main.c:43`: exit 1 if any file fails. "no symbols" keeps exit 0 (`render.c:75-76`). Write errors on stdout are ignored, like nm (`TODO.md`, P0 item). |
| 14 | Errors handled carefully: missing file, directory, non-regular file, permissions, FIFO (§III) | ✅ | `file.c:22-52`. `O_NONBLOCK` keeps a FIFO from hanging, and `S_ISDIR` / `!S_ISREG` / size ≤ 0 are rejected before `mmap`. The `ft_nm:` prefix and `strerror` wording are the "small differences" §III allows. |
| 15 | Never crash; check every offset and string (§III "Be cautious… Check everything") | ✅ | Every file access goes through `offptr` (`safety_utils.c:19-24`), with overflow-safe size math (`:26-39`). Strings must be NUL-terminated inside their table (`safe_cstr_in_table`, `:45-58`). Section and symbol indexes are bounded (`sections.c:21-28`, `symbol_read.c:53-57`, `:36-37`, `symbol_type.c:114`), and `ar` headers are size-checked before access (`archive.c:27-34`). I found no unchecked access. Small leftovers are listed under Issues (SIGBUS on truncation, alignment). |
| 16 | Every parsed value checked against a reference (§III "flags, architecture…") | 🟡 | Checked: `EI_MAG*`, `EI_CLASS`, `EI_DATA`, `EI_VERSION` (`elf_ident.c:48-50`); `e_shentsize` (`section_table.c:88`); `e_shstrndx` range and type (`:93`, `section_names.c:43-45`); every section name (`section_names.c:16-31`); symtab `sh_entsize` and size (`symtab.c:15-22`); strtab type (`symtab.c:33`); symbol bindings and types (`symbol_check.c:34-60`); `ar` header fields (`archive.c:31-33`, `archive_name.c:16-34`). Not checked, on purpose (`TODO.md:22`): `e_machine`, `e_type`, `e_version`, `e_ehsize`. That mirrors nm, but the subject names "architecture" explicitly, so be ready to defend it. |
| 17 | "Behave like the system nm on every other aspect" (§III) | 🟡 | Deliberate differences (`TODO.md:14-22`), all visible in the code. An empty file gets a message where nm is silent (`file.c:28-29`). Corrupt section headers or tables stop with exit 1 where nm may list partial output or exit 0. A malformed archive exits 1 (`archive.c:97-98`, nm exits 0). Thin archives are refused. Bad name offsets print `<corrupt>` (`symbol_check.c:74-77`). Defensible, but each one goes against the literal wording. |
| 18 | Output equal to nm on the evaluation setup (§III: Linux, recommended VM, non-stripped binaries) | ❓ | Cannot be told from the code. `tests/history.csv` records compare 206/206 and robustness 180/180 (at 1142ae3), and valgrind 220/220 and fuzz 7000/7000 (at 1be43a4), on Fedora with nm 2.46.1. `git diff 1be43a4 HEAD -- src ft_nm.h Makefile libft` is empty, so those results apply to the current code. They were never run on Ubuntu, and 32-bit executables and `.so` files were skipped there for lack of `gcc-multilib` (`TODO.md:40`). Core files (`ET_CORE`) and unknown `e_type` values were never compared either: `section_table.c:68` treats any non-`ET_REL` file with `e_shoff == 0` as "no symbols". |
| 19 | External functions: "All the C standard library" (§III) | ❓ | Calls: `printf`, `fprintf`, `fflush`, `malloc`, `free`, `strerror`, `strcoll`, `setlocale` (ISO C), plus `open`, `fstat`, `close`, `mmap`, `munmap` (POSIX, provided by glibc; `file.c:18-80`). Fine if "C standard library" means libc. A strict ISO-C reading would exclude the POSIX calls. Ask, or be ready to justify. |
| 20 | Makefile with the usual rules (§III) | ✅ | `all`, `$(NAME)`, `clean`, `fclean`, `re` (`Makefile:28-51`), plus `test` and `test-quick`, all `.PHONY`. Header dependencies via `-MMD -MP`. Reading the rules, nothing should relink: libft's own rules rebuild `libft.a` only when its sources change. Not run. |
| 21 | libft at the repo root with its own Makefile; the Makefile builds the library, then the project (§III) | 🟡 | `libft/Makefile` exists, is called from `Makefile:33-34`, and `clean`/`fclean` reach it. But `$(NAME): $(OBJS) $(LIBFT)` (`Makefile:30`) makes `make -n` compile all ft_nm objects before libft, the reverse of the order the subject states. |

## Bonus
§IV asks for `-a`, `-g`, `-u`, `-r` and `-p`, and bonuses are graded only if the mandatory part is "EXCELLENT". `TODO.md:3` says "No bonus for this project", which is wrong for subject v4.0.

| # | Requirement (subject §) | Status | Evidence / notes |
|---|---|---|---|
| B1 | `-a`: list debugger-only symbols (§IV) | ❌ | There is no option parsing: `main.c:40-45` passes every argument to `run_file`, so `-a` is opened as a file. `STT_FILE`/`STT_SECTION` symbols are always skipped (`symbol_read.c:69-75`). |
| B2 | `-g`: external symbols only (§IV) | ❌ | No filter by binding in `render.c:25-42`. |
| B3 | `-u`: undefined symbols only (§IV) | ❌ | `is_undef` exists (`render.c:40`) but nothing filters on it. |
| B4 | `-r`: reverse sort (§IV) | ❌ | `sort.c` only sorts ascending. |
| B5 | `-p`: no sort (§IV) | ❌ | `render_symbols` always sorts (`render.c:80`). |

## Submission and repository
- **Layout** ✅: `Makefile`, `ft_nm.h`, `src/` (21 `.c` files) and `libft/` (`Makefile`, `libft.h`, 57 `.c` files) at the repo root. `master` is up to date with origin.
- **No build artifacts tracked** ✅: 99 tracked files, none of them `.o`/`.a`/`.d` or the binary. `.gitignore` covers `*.o`, `*.a`, `*.d`, `/ft_nm`, `/obj/`, `/libft/obj/` and `/tests/build/`.
- **Extra tracked files**: `subject/subject.md`, `TODO.md`, `tests/` (`run_tests.sh`, `gen_inputs.py`, `fuzz.py`, `history.csv`, `tests/src/*`), and now `state.md`. §V does not forbid them, but decide which go into the turned-in repo (`history.csv` is noise there, and the subject itself may not belong).
- **AI transparency** ❌: §II asks to "clearly identify what was generated by AI tools". 24 of 34 commits carry a `Co-Authored-By: Claude` trailer, but no file in the repo says so. There is no README (`TODO.md:42`, still open).
- **libft content**: ft_nm only uses `ft_bzero`, `ft_memcmp`, `ft_memcpy`, `ft_strchr`, `ft_strcmp`, `ft_strlen`, `ft_strncmp`, `ft_tolower` and `ft_toupper`. The rest (`get_next_line`, `ft_printf`, the list functions) is unused but allowed.
- **Norm** ❓: this subject does not mention it. `TODO.md` says every file passes, and `history.csv` records norm 87/87 at 1142ae3. I could not re-check, because the local norminette install is broken.

## Issues spotted in the code
1. **Makefile build order**: `Makefile:30` `$(NAME): $(OBJS) $(LIBFT)` builds the ft_nm objects before libft (as `make -n` shows). §III says the library comes first. Fix: `$(NAME): $(LIBFT) $(OBJS)`.
2. **Deliberate differences from nm** (§III "every other aspect"): `file.c:28-29` (empty file), `archive.c:87-88` (thin archives refused), `archive.c:97-98` and `:99-100` (exit 1 on a malformed archive or a failing member), exit 1 on corrupt tables (`section_table.c`, `section_names.c`, `symtab.c`). This is the most likely point of challenge in the defense.
3. **e_type is never read except for `ET_REL`** (`section_table.c:68`): a core file or an unknown `e_type` with `e_shoff == 0` prints "no symbols" and exits 0. I don't know what nm prints here; compare on the VM.
4. **Wrong TODO claim**: `TODO.md:3` says there is no bonus, but §IV lists five options.
5. **`ft_strncmp` reads one byte too far** (`libft/ft_strncmp.c:20`): it tests `s1[i] || s2[i]` before `i < n`, so it reads index `n` when the first `n` bytes match. Today's callers (`symbol_type.c:18-22,40`, `archive.c:45`) only hit this on a NUL-terminated string or inside the 60-byte `ar` header, so nothing reads out of bounds now. Still, swap the two tests.
6. **SIGBUS if the file shrinks while mapped** (`file.c:63`): §III names "bus error" explicitly. It can only happen if another process truncates the file during the run, so the risk is very low, but know the answer if asked.
7. **Misaligned struct pointers** (`sections.c:62-64`, `symbol_read.c:60-62`, `elf_header.c:23-25`): mapped bytes are cast to `t_elf*` pointers, and archive members are only 2-byte aligned. Every read is byte by byte (`readers.c:19-37`), so this is harmless on x86, but `&ptr->field` on a misaligned pointer is formally undefined behavior (UBSan's alignment check would flag it).

## Next steps
1. Run `make test` on the recommended Ubuntu VM with `gcc-multilib` installed, so 32-bit executables and `.so` files are compared (§III asks for x86_32 binaries). Fix any diff from that nm version. While there, check core files and odd `e_type` values (Issue 3).
2. Swap the prerequisites at `Makefile:30` so libft builds first (§III), then check `make`, `make` (no relink), `make re`, `make clean` and `make fclean` from a fresh clone.
3. Add a short README stating how AI was used (§II), and fix `TODO.md:3` (there is a bonus).
4. Settle the "All the C standard library" question for `open`, `fstat`, `mmap`, `munmap` and `close`: ask, or be ready to justify them (§III).
5. Decide on each deliberate difference from nm (Issue 2): align with nm where it's cheap (empty file silent with exit 1, archive exit codes), and prepare a one-line justification for the others.
6. Swap the two tests in `ft_strncmp` (Issue 5). Optionally, read headers through offsets instead of struct casts (Issue 7).
7. Decide what stays in the turned-in repo (`subject/`, `TODO.md`, `tests/`, `tests/history.csv`, `state.md`).
8. Only once the mandatory part is solid, do the bonus (§IV): parse options in `main.c`, let `-a` bypass `should_skip_symbol`, filter on binding for `-g` and on `is_undef` for `-u` in `fill_symbol`, flip the comparison in `sort.c` for `-r`, and skip `sort_symbols` for `-p`.
9. Optionally, repair the local norminette install and re-run the norm section. The subject does not require it.
