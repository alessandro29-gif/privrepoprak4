# privrepoprak4

[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/BiAUeizt)
<div align=center>

|    NRP     |           Nama             |
| :--------: |       :------------:       |
| xxxxxxxxxx | xxxxxxx                    |
| xxxxxxxxxx | xxxxxxx                    |
| xxxxxxxxxx | xxxxxxx                    |

# Praktikum Modul 4 _(Module 4 Lab Work)_

</div>

### Daftar Soal _(Task List)_

- [Task 1 - MirrorFS](/task-1/)

- [Task 2 - The Plagiarist's Trap](/task-2/)

- [Task 3 - SumbulOS — The Piping Gauntlet](/task-3/)

---

### Laporan Resmi Praktikum Modul 4 _(Module 4 Lab Work Report)_

Tulis laporan di template berikut!

_Write your lab work on the template here!_

---

# Task 1 - MirrorFS

## A. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh  
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

```
#define FUSE_USE_VERSION 28
#include <fuse.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <fcntl.h>
#include <dirent.h>
#include <sys/time.h>
```
Penjelasan:
1. Ngebuat fuse system
2. Library standar I/O
3. Library untuk manipulasi string
4. Library system call
5. Library control file descriptor
6. Library manipulate dan baca directory/folder

```
static const char *dirpath = "/home/bagas/reports";
```
Memunculkan dan ngebaca isi folder /home/bagas/reports

```
res = lstat(fpath, stbuf);
```
Digunakan untuk mngecek dokumen dan atribut di dalamnya

```
while ((de = readdir(dp)) != NULL) {
if (filler(buf, de->d_name, &st, 0)) break;
}
```
Digunakan untuk membaca isi dari folder/directory satu per satu kemudian nama nama file yang ada di directory tersebut dimunculkan ke layar

```
static struct fuse_operations xmp_oper = {
.getattr = xmpgetattrr,
.readdir = xmpreaddirectry,
.read    = xmpread,
};
```
Digunakan sebagai sebuah alat transportasi yang maksudnya akan dikenali oleh libraary fuse

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

- <img width="463" height="226" alt="image" src="https://github.com/user-attachments/assets/e0e47d8f-89e5-4769-a11b-ee18b00bbc67" />
- <img width="1161" height="40" alt="image" src="https://github.com/user-attachments/assets/944d8987-5a95-425a-b3c1-d374356703a5" />
- <img width="814" height="183" alt="image" src="https://github.com/user-attachments/assets/e167cfbc-6aef-4e20-aaec-4c5e69c93668" />



### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

- mirror.fs
```
#define FUSE_USE_VERSION 28
#include <fuse.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <fcntl.h>
#include <dirent.h>
#include <errno.h>
#include <sys/time.h>

static const char *dirpath = "/home/bagas/reports";
static int xmpgetattrr(const char *path, struct stat *stbuf) {
int res;
char fpath[1000];
sprintf(fpath, "%s%s", dirpath, path);
res = lstat(fpath, stbuf);
if (res == -1) return -errno;
return 0;
}

static int xmpreaddirectry(const char *path, void *buf, fuse_fill_dir_t filler, off_t offset, struct fuse_file_info *fi) {
char fpath[1000];
if (strcmp(path, "/") == 0) {
path = dirpath;
sprintf(fpath, "%s", path);
} else {
sprintf(fpath, "%s%s", dirpath, path);
}

DIR *dp;
struct dirent *de;
(void) offset;
(void) fi;

dp = opendir(fpath);
if (dp == NULL) return -errno;
while ((de = readdir(dp)) != NULL) {
struct stat st;
memset(&st, 0, sizeof(st));
st.st_ino  = de->d_ino;
st.st_mode = de->d_type << 12;
if (filler(buf, de->d_name, &st, 0)) break;
}
closedir(dp);
return 0;
}

static int xmpread(const char *path, char *buf, size_t size, off_t offset,
struct fuse_file_info *fi) {
char fpath[1000];
if (strcmp(path, "/") == 0) {
path = dirpath;
sprintf(fpath, "%s", path);
} else {
sprintf(fpath, "%s%s", dirpath, path);
}

int fd;
int res;
(void) fi;
fd = open(fpath, O_RDONLY);
 if (fd == -1) return -errno;
 res = pread(fd, buf, size, offset);
if (res == -1) res = -errno;
 close(fd);
return res;
}

static struct fuse_operations xmp_oper = {
.getattr = xmpgetattrr,
 .readdir = xmpreaddirectry,
.read    = xmpread,
};
int main(int argc, char *argv[]) {
umask(0);
return fuse_main(argc, argv, &xmp_oper, NULL);
}
```

## B. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh  
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

```
static int xmpwrite(const char *path, const char *buf, size_t size,
off_t offset, struct fuse_file_info *fi) {
return -EROFS;
}
```
Digunakan untuk menolak operasi mengubah ubah/write isi dari file

```
static int xmpcr(const char *path, mode_t mode,
struct fuse_file_info *fi) {
return -EROFS;
}
```
Digunakan untuk mengcreate file baru

```
static int xmpdirect(const char *path, mode_t mode) {
return -EROFS;
}
```
Digunakan untuk mengcreate directory/folder baru

```
static int xmpunlink(const char *path) {
return -EROFS;
}
```
Digunakan untuk menolak penghapusan file

```
static int xmprmd(const char *path) {
return -EROFS;
}
```
DIgunakan untuk menolak menghapus directory/foldr

```
static int xmprename(const char *from, const char *to) {
return -EROFS;
}
```
Digunakan untuk menolak merename file

```
static int xmpchmod(const char *path, mode_t mode) {
return -EROFS;
}
```
Digunakan untuk menolak mengubah permission

```
static int xmpchown(const char *path, uid_t uid, gid_t gid) {
return -EROFS;
}
```
Digunakan untuk menolak perubahan owner, uid dan gid

```
static int xmptruncate(const char *path, off_t size) {
return -EROFS;
}
```

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

- <img width="736" height="92" alt="image" src="https://github.com/user-attachments/assets/d62c3d88-5179-49b0-bd1e-a5b5beec3e8d" />


### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

- mirror.fs
```
#define FUSE_USE_VERSION 28
#include <fuse.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <fcntl.h>
#include <dirent.h>
#include <errno.h>
#include <sys/time.h>

static const char *dirpath = "/home/bagas/reports";
static int xmpgetattrr(const char *path, struct stat *stbuf) {
int res;
char fpath[1000];
sprintf(fpath, "%s%s", dirpath, path);
res = lstat(fpath, stbuf);
if (res == -1) return -errno;
return 0;
}

static int xmpreaddirectry(const char *path, void *buf, fuse_fill_dir_t filler, off_t offset, struct fuse_file_info *fi) {
char fpath[1000];
if (strcmp(path, "/") == 0) {
path = dirpath;
sprintf(fpath, "%s", path);
} else {
sprintf(fpath, "%s%s", dirpath, path);
}

DIR *dp;
struct dirent *de;
(void) offset;
(void) fi;

dp = opendir(fpath);
if (dp == NULL) return -errno;
while ((de = readdir(dp)) != NULL) {
struct stat st;
memset(&st, 0, sizeof(st));
st.st_ino  = de->d_ino;
st.st_mode = de->d_type << 12;
if (filler(buf, de->d_name, &st, 0)) break;
}
closedir(dp);
return 0;
}

static int xmpread(const char *path, char *buf, size_t size, off_t offset,
struct fuse_file_info *fi) {
char fpath[1000];
if (strcmp(path, "/") == 0) {
path = dirpath;
sprintf(fpath, "%s", path);
} else {
sprintf(fpath, "%s%s", dirpath, path);
}

int fd;
int res;
(void) fi;
fd = open(fpath, O_RDONLY);
 if (fd == -1) return -errno;
 res = pread(fd, buf, size, offset);
if (res == -1) res = -errno;
 close(fd);
return res;
}
static int xmpwrite(const char *path, const char *buf, size_t size,
off_t offset, struct fuse_file_info *fi) {
return -EROFS;
}
static int xmpcr(const char *path, mode_t mode,
struct fuse_file_info *fi) {
return -EROFS;
}
static int xmpdirect(const char *path, mode_t mode) {
return -EROFS;
}

static int xmpunlink(const char *path) {
return -EROFS;
}

static int xmprmd(const char *path) {
return -EROFS;
}

static int xmprename(const char *from, const char *to) {
return -EROFS;
}

static int xmpchmod(const char *path, mode_t mode) {
return -EROFS;
}
static int xmpchown(const char *path, uid_t uid, gid_t gid) {
return -EROFS;
}
static int xmptruncate(const char *path, off_t size) {
return -EROFS;
}
static int xmpmkn(const char *path, mode_t mode, dev_t rdev) {
return -EROFS;
}
static struct fuse_operations xmp_oper = {
.getattr  = xmpgetattrr,
 .readdir  = xmpreaddirectry,
.read     = xmpread,
.write    = xmpwrite,
.create   = xmpcr,
.mkdir    = xmpdirect,
.unlink   = xmpunlink,
 .rmdir    = xmprmd,
.rename   = xmprename,
.chmod    = xmpchmod,
.chown    = xmpchown,
.truncate = xmptruncate,
 .mknod    = xmpmkn,
};
int main(int argc, char *argv[]) {
umask(0);
return fuse_main(argc, argv, &xmp_oper, NULL);
}
```

## C. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh  
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

```
const char *filename = strrchr(path, '/');
filename = filename ? filename + 1 : path;
```
Digunakan untuk mencari karakter / di path yang digunakan nantinya untuk mencari filename lebih mudah

```
if (strncmp(filename, "LAPORAN_", 8) == 0) {
const char *realname = filename + 8;
snprintf(fpath, sizeof(fpath), "%s/%s", dirpath, realname);
}
```
Digunakan untuk mengecek terlebih dahulu apakah tulisan filenya sudah LAPORAN_ atau belum, karena belum maka nanti lanjut penambahan tulisan format filename

```
char prefixed[1000];
snprintf(prefixed, sizeof(prefixed), "LAPORAN_%s", de->d_name);
if (filler(buf, prefixed, &st, 0)) break;
```
Digunakan untuk menambahkan/"menggabungkan" penamaannya dengan LAPORAN_ di depan filenamenya

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

- <img width="907" height="60" alt="image" src="https://github.com/user-attachments/assets/9089e369-bcd0-4ced-ba6f-1840da52bbcf" />


### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

- mirror.fs
```
#define FUSE_USE_VERSION 28
#include <fuse.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <fcntl.h>
#include <dirent.h>
#include <errno.h>
#include <sys/time.h>

static const char *dirpath = "/home/bagas/reports";
static int xmpgetattrr(const char *path, struct stat *stbuf) {
int res;
char fpath[1000];
const char *filename = strrchr(path, '/');
filename = filename ? filename + 1 : path;
if (strncmp(filename, "LAPORAN_", 8) == 0) {
const char *realname = filename + 8;
snprintf(fpath, sizeof(fpath), "%s/%s", dirpath, realname);
} 
else {
sprintf(fpath, "%s%s", dirpath, path);
}
res = lstat(fpath, stbuf);
if (res == -1) return -errno;
return 0;
}

static int xmpreaddirectry(const char *path, void *buf, fuse_fill_dir_t filler, off_t offset, struct fuse_file_info *fi) {
char fpath[1000];
if (strcmp(path, "/") == 0) {
path = dirpath;
sprintf(fpath, "%s", path);
} else {
sprintf(fpath, "%s%s", dirpath, path);
}

DIR *dp;
struct dirent *de;
(void) offset;
(void) fi;

dp = opendir(fpath);
if (dp == NULL) return -errno;
while ((de = readdir(dp)) != NULL) {
if (strcmp(de->d_name, ".") == 0 || strcmp(de->d_name, "..") == 0) continue;
struct stat st;
memset(&st, 0, sizeof(st));
st.st_ino  = de->d_ino;
st.st_mode = de->d_type << 12;
char prefixed[1000];
snprintf(prefixed, sizeof(prefixed), "LAPORAN_%s", de->d_name);
if (filler(buf, prefixed, &st, 0)) break;
}
closedir(dp);
return 0;
}

static int xmpread(const char *path, char *buf, size_t size, off_t offset,
struct fuse_file_info *fi) {
char fpath[1000];
if (strcmp(path, "/") == 0) {
path = dirpath;
sprintf(fpath, "%s", path);
} else {
sprintf(fpath, "%s%s", dirpath, path);
}

int fd;
int res;
(void) fi;
fd = open(fpath, O_RDONLY);
 if (fd == -1) return -errno;
 res = pread(fd, buf, size, offset);
if (res == -1) res = -errno;
 close(fd);
return res;
}
static int xmpwrite(const char *path, const char *buf, size_t size,
off_t offset, struct fuse_file_info *fi) {
return -EROFS;
}
static int xmpcr(const char *path, mode_t mode,
struct fuse_file_info *fi) {
return -EROFS;
}
static int xmpdirect(const char *path, mode_t mode) {
return -EROFS;
}

static int xmpunlink(const char *path) {
return -EROFS;
}

static int xmprmd(const char *path) {
return -EROFS;
}

static int xmprename(const char *from, const char *to) {
return -EROFS;
}

static int xmpchmod(const char *path, mode_t mode) {
return -EROFS;
}
static int xmpchown(const char *path, uid_t uid, gid_t gid) {
return -EROFS;
}
static int xmptruncate(const char *path, off_t size) {
return -EROFS;
}
static int xmpmkn(const char *path, mode_t mode, dev_t rdev) {
return -EROFS;
}
static struct fuse_operations xmp_oper = {
.getattr  = xmpgetattrr,
 .readdir  = xmpreaddirectry,
.read     = xmpread,
.write    = xmpwrite,
.create   = xmpcr,
.mkdir    = xmpdirect,
.unlink   = xmpunlink,
 .rmdir    = xmprmd,
.rename   = xmprename,
.chmod    = xmpchmod,
.chown    = xmpchown,
.truncate = xmptruncate,
 .mknod    = xmpmkn,
};
int main(int argc, char *argv[]) {
umask(0);
return fuse_main(argc, argv, &xmp_oper, NULL);
}
```

## D. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh  
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

```
const char *ext = strrchr(de->d_name, '.');
if (ext == NULL || strcmp(ext, ".txt") != 0) continue;
```
Penjelasan:
DIgunakan untuk mengecek ekstensi tiap tiap file, bakalan fokus ke .txt aja

```
const char *ext = strrchr(fpath, '.');
if (ext == NULL || strcmp(ext, ".txt") != 0) return -ENOENT;
```
DIgunakan untuk mengecek ekstensi tiap tiap file, bakalan fokus ke .txt aja

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

- <img width="802" height="76" alt="image" src="https://github.com/user-attachments/assets/14a34e48-9012-4d5b-8d89-5510425d9910" />

### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

- mirror.fs
```
#define FUSE_USE_VERSION 28
#include <fuse.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <fcntl.h>
#include <dirent.h>
#include <errno.h>
#include <sys/time.h>

static const char *dirpath = "/home/bagas/reports";
static int xmpgetattrr(const char *path, struct stat *stbuf) {
int res;
char fpath[1000];
const char *filename = strrchr(path, '/');
filename = filename ? filename + 1 : path;
if (strncmp(filename, "LAPORAN_", 8) == 0) {
const char *realname = filename + 8;
const char *ext = strrchr(realname, '.');
if (ext == NULL || strcmp(ext, ".txt") != 0) return -ENOENT;
snprintf(fpath, sizeof(fpath), "%s/%s", dirpath, realname);
} 
else {
sprintf(fpath, "%s%s", dirpath, path);
}
res = lstat(fpath, stbuf);
if (res == -1) return -errno;
return 0;
}

static int xmpreaddirectry(const char *path, void *buf, fuse_fill_dir_t filler, off_t offset, struct fuse_file_info *fi) {
char fpath[1000];
if (strcmp(path, "/") == 0) {
path = dirpath;
sprintf(fpath, "%s", path);
} else {
sprintf(fpath, "%s%s", dirpath, path);
}

DIR *dp;
struct dirent *de;
(void) offset;
(void) fi;

dp = opendir(fpath);
if (dp == NULL) return -errno;
while ((de = readdir(dp)) != NULL) {
if (strcmp(de->d_name, ".") == 0 || strcmp(de->d_name, "..") == 0) continue;
const char *ext = strrchr(de->d_name, '.');
if (ext == NULL || strcmp(ext, ".txt") != 0) continue;
struct stat st;
memset(&st, 0, sizeof(st));
st.st_ino  = de->d_ino;
st.st_mode = de->d_type << 12;
char prefixed[1000];
snprintf(prefixed, sizeof(prefixed), "LAPORAN_%s", de->d_name);
if (filler(buf, prefixed, &st, 0)) break;
}
closedir(dp);
return 0;
}

static int xmpread(const char *path, char *buf, size_t size, off_t offset, struct fuse_file_info *fi) {
char fpath[1000];
const char *filename = strrchr(path, '/');
filename = filename ? filename + 1 : path;
if (strncmp(filename, "LAPORAN_", 8) == 0) {
const char *realname = filename + 8;
snprintf(fpath, sizeof(fpath), "%s/%s", dirpath, realname);
} 
else {
sprintf(fpath, "%s%s", dirpath, path);
}
int fd;
int res;
(void) fi;
fd = open(fpath, O_RDONLY);
 if (fd == -1) return -errno;
 res = pread(fd, buf, size, offset);
if (res == -1) res = -errno;
 close(fd);
return res;
}
static int xmpwrite(const char *path, const char *buf, size_t size,
off_t offset, struct fuse_file_info *fi) {
return -EROFS;
}
static int xmpcr(const char *path, mode_t mode,
struct fuse_file_info *fi) {
return -EROFS;
}
static int xmpdirect(const char *path, mode_t mode) {
return -EROFS;
}

static int xmpunlink(const char *path) {
return -EROFS;
}

static int xmprmd(const char *path) {
return -EROFS;
}

static int xmprename(const char *from, const char *to) {
return -EROFS;
}

static int xmpchmod(const char *path, mode_t mode) {
return -EROFS;
}
static int xmpchown(const char *path, uid_t uid, gid_t gid) {
return -EROFS;
}
static int xmptruncate(const char *path, off_t size) {
return -EROFS;
}
static int xmpmkn(const char *path, mode_t mode, dev_t rdev) {
return -EROFS;
}
static struct fuse_operations xmp_oper = {
.getattr  = xmpgetattrr,
 .readdir  = xmpreaddirectry,
.read     = xmpread,
.write    = xmpwrite,
.create   = xmpcr,
.mkdir    = xmpdirect,
.unlink   = xmpunlink,
 .rmdir    = xmprmd,
.rename   = xmprename,
.chmod    = xmpchmod,
.chown    = xmpchown,
.truncate = xmptruncate,
 .mknod    = xmpmkn,
};
int main(int argc, char *argv[]) {
umask(0);
return fuse_main(argc, argv, &xmp_oper, NULL);
}
```

---

# Task 2 - The Plagiarist's Trap

## A. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh  
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

1. Masuk ke mode superuser untuk menambah user
2. Gunakan ``` useradd -m -s /bin/bash CodeCopier``` untuk menambah user CodeCopier
3. Gunakan ```passwd CodeCopier``` untuk menambah password
4. Masukkan password
5. Ulangi hal yg sama untuk user lainnya
- 

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

<img width="418" height="198" alt="Screenshot 2026-05-28 at 11 39 01" src="https://github.com/user-attachments/assets/d867b26c-e757-47cd-8a33-d731904b0f89" />


- 

### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

```
ubuntu@ubuntu:~/sisop-modul-4-a03/task-2$ sudo su
[sudo] password for ubuntu: 
root@ubuntu:/home/ubuntu/sisop-modul-4-a03/task-2# useradd -m -s /bin/bash CodeCopier
root@ubuntu:/home/ubuntu/sisop-modul-4-a03/task-2# passwd CodeCopier
New password: 
BAD PASSWORD: The password fails the dictionary check - it is based on a dictionary word
Retype new password: 
passwd: password updated successfully
root@ubuntu:/home/ubuntu/sisop-modul-4-a03/task-2# useradd -m -s /bin/bash AlgoAnna
root@ubuntu:/home/ubuntu/sisop-modul-4-a03/task-2# passwd AlgoAnna
New password: 
BAD PASSWORD: The password is shorter than 8 characters
Retype new password: 
passwd: password updated successfully
root@ubuntu:/home/ubuntu/sisop-modul-4-a03/task-2# useradd -m -s /bin/bash BinaryBen
root@ubuntu:/home/ubuntu/sisop-modul-4-a03/task-2# passwd BinaryBen
New password: 
BAD PASSWORD: The password is shorter than 8 characters
Retype new password: 
passwd: password updated successfully
root@ubuntu:/home/ubuntu/sisop-modul-4-a03/task-2# grep -E "CodeCopier|AlgoAnna|BinaryBen" /etc/passwd
CodeCopier:x:1001:1001::/home/CodeCopier:/bin/bash
AlgoAnna:x:1002:1002::/home/AlgoAnna:/bin/bash
BinaryBen:x:1003:1003::/home/BinaryBen:/bin/bash
root@ubuntu:/home/ubuntu/sisop-modul-4-a03/task-2# exit
exit
```

- 

## B. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

1. Perbaiki kode troll_skeleton.c pada fungsi ```static int troll_readdir```
2. Tambahkan ```filler(buf, "submit.txt", NULL, 0);``` supaya file submit.txt terlihat
3. Compile ulang program dengan ```gcc -Wall troll_skeleton.c -o troll `pkg-config fuse --cflags --libs` ```
4. Buat direktori mount point menggunakan ```sudo mkdir -p /mnt/honeypot```
5. Jalankan fuse filesystem dengan ```sudo ./troll /mnt/honeypot``
6. Cek keberadaan file submit.txt dengan ls -la /mnt/honeypot

- 

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

<img width="607" height="139" alt="Screenshot 2026-05-28 at 11 47 56" src="https://github.com/user-attachments/assets/cafb70fb-cab0-4942-972c-7b1f52982626" />


- 

### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

```
static int troll_readdir(const char *path, void *buf, fuse_fill_dir_t filler,
                         off_t offset, struct fuse_file_info *fi) {
    if (strcmp(path, "/") != 0)
        return -ENOENT;

    filler(buf, ".",  NULL, 0);
    filler(buf, "..", NULL, 0);

    /* BUG (PART B): something is missing here. */
    filler(buf, "secret_solution.txt", NULL, 0);
filler(buf, "submit.txt", NULL, 0); /*fixed part B*/
    return 0;
}
```

- 

## C. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

- 

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

<img width="631" height="177" alt="Screenshot 2026-05-28 at 12 22 13" src="https://github.com/user-attachments/assets/73304eac-a792-49ea-b97b-be604e89ba73" />


- 

### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

```
static int troll_read(const char *path, char *buf, size_t size,
                      off_t offset, struct fuse_file_info *fi) {
        struct fuse_context *ctx = fuse_get_context();
    uid_t uid = ctx->uid;

    struct passwd *pw = getpwuid(uid);
    const char *user = (pw && pw->pw_name) ? pw->pw_name : "unknown";

const char *data = "";

if(strcmp(path, file1) == 0) {
if(strcmp(user, target_user) == 0){ 
data = "Algorithm walkthrough: Use dynamic programming with memoization on overlapping subproblems>
} else { 
data = "CodeCopier's plagiarized assignments archive!!.txt\n"
}
}
```

- 

## D. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

- 

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

- 

### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

- 

## E. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

- 

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

- 

### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

- 

---

# Task 3 - SumbulOS — The Piping Gauntlet

## A. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

- 

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

- 

### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

- 

## B. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

- 

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

- 

### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

- 

## C. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

- 

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

- 

### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

- 

## D. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

- 

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

- 

### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

- 

## E. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

- 

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

- 

### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

- 

---

### Revisi Praktikum Modul 4 _(Module 4 Lab Work Revision)_

Tuliskan hanya bagian yang direvisi pada template berikut.  
_Only write the revised sections using the template below._

Gunakan format yang sama seperti pada laporan utama.  
_Use the same format as in the main report._

---

# Task [] - []

## []. Langkah-langkah & Potongan Kode, Screenshot, Kode Penuh  
_(Steps & Code Snippets, Screenshot, Full Code)_

### Langkah-langkah & Potongan Kode _(Steps & Code Snippets)_
Jelaskan langkah-langkah yang dilakukan dan berikan potongan kode dari langkah-langkah yang kalian jelaskan jika ada.  
_Explain the steps performed and include relevant code snippets from the steps you describe if applicable._

- 

### Screenshot _(Screenshot)_
Masukkan screenshot hasil eksekusi program atau proses yang relevan.  
_Insert screenshots of program execution results or other relevant processes._

- 

### Kode Penuh _(Full Code)_
Masukkan kode lengkap yang digunakan untuk menyelesaikan bagian ini.  
_Insert the full source code used to solve this section._

- 

...
