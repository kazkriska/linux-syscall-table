<table>
  <thead>
    <tr>
      <td>%rax</td>
      <td>Name</td>
      <td>Manual</td>
      <td>Entry point</td>
      <td>Arguments</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0</td>
      <td>read</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/read.2.en.html">read(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbread%5Cb%2F&type=code">sys_read</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: char *buf<br>%rdx: size_t count</td>
    </tr>
    <tr>
      <td>1</td>
      <td>write</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/write.2.en.html">write(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbwrite%5Cb%2F&type=code">sys_write</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: const char *buf<br>%rdx: size_t count</td>
    </tr>
    <tr>
      <td>2</td>
      <td>open</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/open.2.en.html">open(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbopen%5Cb%2F&type=code">sys_open</a></td>
      <td>%rdi: const char *filename<br>%rsi: int flags<br>%rdx: umode_t mode</td>
    </tr>
    <tr>
      <td>3</td>
      <td>close</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/close.2.en.html">close(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbclose%5Cb%2F&type=code">sys_close</a></td>
      <td>%rdi: unsigned int fd</td>
    </tr>
    <tr>
      <td>4</td>
      <td>stat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/stat.2.en.html">stat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbnewstat%5Cb%2F&type=code">sys_newstat</a></td>
      <td>%rdi: const char *filename<br>%rsi: struct stat *statbuf</td>
    </tr>
    <tr>
      <td>5</td>
      <td>fstat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fstat.2.en.html">fstat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbnewfstat%5Cb%2F&type=code">sys_newfstat</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: struct stat *statbuf</td>
    </tr>
    <tr>
      <td>6</td>
      <td>lstat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/lstat.2.en.html">lstat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbnewlstat%5Cb%2F&type=code">sys_newlstat</a></td>
      <td>%rdi: const char *filename<br>%rsi: struct stat *statbuf</td>
    </tr>
    <tr>
      <td>7</td>
      <td>poll</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/poll.2.en.html">poll(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpoll%5Cb%2F&type=code">sys_poll</a></td>
      <td>%rdi: struct pollfd *ufds<br>%rsi: unsigned int nfds<br>%rdx: int timeout</td>
    </tr>
    <tr>
      <td>8</td>
      <td>lseek</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/lseek.2.en.html">lseek(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblseek%5Cb%2F&type=code">sys_lseek</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: off_t offset<br>%rdx: unsigned int whence</td>
    </tr>
    <tr>
      <td>9</td>
      <td>mmap</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mmap.2.en.html">mmap(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbksys_mmap_pgoff%5Cb%2F&type=code">sys_ksys_mmap_pgoff</a></td>
      <td>%rdi: unsigned long addr<br>%rsi: unsigned long len<br>%rdx: unsigned long prot<br>%r10: unsigned long flags<br>%r8: unsigned long fd<br>%r9: unsigned long pgoff</td>
    </tr>
    <tr>
      <td>10</td>
      <td>mprotect</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mprotect.2.en.html">mprotect(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmprotect%5Cb%2F&type=code">sys_mprotect</a></td>
      <td>%rdi: unsigned long start<br>%rsi: size_t len<br>%rdx: unsigned long prot</td>
    </tr>
    <tr>
      <td>11</td>
      <td>munmap</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/munmap.2.en.html">munmap(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmunmap%5Cb%2F&type=code">sys_munmap</a></td>
      <td>%rdi: unsigned long addr<br>%rsi: size_t len</td>
    </tr>
    <tr>
      <td>12</td>
      <td>brk</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/brk.2.en.html">brk(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbbrk%5Cb%2F&type=code">sys_brk</a></td>
      <td>%rdi: unsigned long brk</td>
    </tr>
    <tr>
      <td>13</td>
      <td>rt_sigaction</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/rt_sigaction.2.en.html">rt_sigaction(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrt_sigaction%5Cb%2F&type=code">sys_rt_sigaction</a></td>
      <td>%rdi: int<br>%rsi: const struct sigaction *<br>%rdx: struct sigaction *<br>%r10: size_t</td>
    </tr>
    <tr>
      <td>14</td>
      <td>rt_sigprocmask</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/rt_sigprocmask.2.en.html">rt_sigprocmask(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrt_sigprocmask%5Cb%2F&type=code">sys_rt_sigprocmask</a></td>
      <td>%rdi: int how<br>%rsi: sigset_t *set<br>%rdx: sigset_t *oset<br>%r10: size_t sigsetsize</td>
    </tr>
    <tr>
      <td>15</td>
      <td>rt_sigreturn</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/rt_sigreturn.2.en.html">rt_sigreturn(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrt_sigreturn%5Cb%2F&type=code">sys_rt_sigreturn</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>16</td>
      <td>ioctl</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/ioctl.2.en.html">ioctl(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbioctl%5Cb%2F&type=code">sys_ioctl</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: unsigned int cmd<br>%rdx: unsigned long arg</td>
    </tr>
    <tr>
      <td>17</td>
      <td>pread64</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pread64.2.en.html">pread64(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpread64%5Cb%2F&type=code">sys_pread64</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: char *buf<br>%rdx: size_t count<br>%r10: loff_t pos</td>
    </tr>
    <tr>
      <td>18</td>
      <td>pwrite64</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pwrite64.2.en.html">pwrite64(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpwrite64%5Cb%2F&type=code">sys_pwrite64</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: const char *buf<br>%rdx: size_t count<br>%r10: loff_t pos</td>
    </tr>
    <tr>
      <td>19</td>
      <td>readv</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/readv.2.en.html">readv(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbreadv%5Cb%2F&type=code">sys_readv</a></td>
      <td>%rdi: unsigned long fd<br>%rsi: const struct iovec *vec<br>%rdx: unsigned long vlen</td>
    </tr>
    <tr>
      <td>20</td>
      <td>writev</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/writev.2.en.html">writev(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbwritev%5Cb%2F&type=code">sys_writev</a></td>
      <td>%rdi: unsigned long fd<br>%rsi: const struct iovec *vec<br>%rdx: unsigned long vlen</td>
    </tr>
    <tr>
      <td>21</td>
      <td>access</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/access.2.en.html">access(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbaccess%5Cb%2F&type=code">sys_access</a></td>
      <td>%rdi: const char *filename<br>%rsi: int mode</td>
    </tr>
    <tr>
      <td>22</td>
      <td>pipe</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pipe.2.en.html">pipe(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpipe%5Cb%2F&type=code">sys_pipe</a></td>
      <td>%rdi: int *fildes</td>
    </tr>
    <tr>
      <td>23</td>
      <td>select</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/select.2.en.html">select(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbselect%5Cb%2F&type=code">sys_select</a></td>
      <td>%rdi: int n<br>%rsi: fd_set *inp<br>%rdx: fd_set *outp<br>%r10: fd_set *exp<br>%r8: struct __kernel_old_timeval *tvp</td>
    </tr>
    <tr>
      <td>24</td>
      <td>sched_yield</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sched_yield.2.en.html">sched_yield(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsched_yield%5Cb%2F&type=code">sys_sched_yield</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>25</td>
      <td>mremap</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mremap.2.en.html">mremap(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmremap%5Cb%2F&type=code">sys_mremap</a></td>
      <td>%rdi: unsigned long addr<br>%rsi: unsigned long old_len<br>%rdx: unsigned long new_len<br>%r10: unsigned long flags<br>%r8: unsigned long new_addr</td>
    </tr>
    <tr>
      <td>26</td>
      <td>msync</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/msync.2.en.html">msync(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmsync%5Cb%2F&type=code">sys_msync</a></td>
      <td>%rdi: unsigned long start<br>%rsi: size_t len<br>%rdx: int flags</td>
    </tr>
    <tr>
      <td>27</td>
      <td>mincore</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mincore.2.en.html">mincore(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmincore%5Cb%2F&type=code">sys_mincore</a></td>
      <td>%rdi: unsigned long start<br>%rsi: size_t len<br>%rdx: unsigned char * vec</td>
    </tr>
    <tr>
      <td>28</td>
      <td>madvise</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/madvise.2.en.html">madvise(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmadvise%5Cb%2F&type=code">sys_madvise</a></td>
      <td>%rdi: unsigned long start<br>%rsi: size_t len<br>%rdx: int behavior</td>
    </tr>
    <tr>
      <td>29</td>
      <td>shmget</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/shmget.2.en.html">shmget(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbshmget%5Cb%2F&type=code">sys_shmget</a></td>
      <td>%rdi: key_t key<br>%rsi: size_t size<br>%rdx: int flag</td>
    </tr>
    <tr>
      <td>30</td>
      <td>shmat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/shmat.2.en.html">shmat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbshmat%5Cb%2F&type=code">sys_shmat</a></td>
      <td>%rdi: int shmid<br>%rsi: char *shmaddr<br>%rdx: int shmflg</td>
    </tr>
    <tr>
      <td>31</td>
      <td>shmctl</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/shmctl.2.en.html">shmctl(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbshmctl%5Cb%2F&type=code">sys_shmctl</a></td>
      <td>%rdi: int shmid<br>%rsi: int cmd<br>%rdx: struct shmid_ds *buf</td>
    </tr>
    <tr>
      <td>32</td>
      <td>dup</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/dup.2.en.html">dup(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbdup%5Cb%2F&type=code">sys_dup</a></td>
      <td>%rdi: unsigned int fildes</td>
    </tr>
    <tr>
      <td>33</td>
      <td>dup2</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/dup2.2.en.html">dup2(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbdup2%5Cb%2F&type=code">sys_dup2</a></td>
      <td>%rdi: unsigned int oldfd<br>%rsi: unsigned int newfd</td>
    </tr>
    <tr>
      <td>34</td>
      <td>pause</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pause.2.en.html">pause(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpause%5Cb%2F&type=code">sys_pause</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>35</td>
      <td>nanosleep</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/nanosleep.2.en.html">nanosleep(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbnanosleep%5Cb%2F&type=code">sys_nanosleep</a></td>
      <td>%rdi: struct __kernel_timespec *rqtp<br>%rsi: struct __kernel_timespec *rmtp</td>
    </tr>
    <tr>
      <td>36</td>
      <td>getitimer</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getitimer.2.en.html">getitimer(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetitimer%5Cb%2F&type=code">sys_getitimer</a></td>
      <td>%rdi: int which<br>%rsi: struct __kernel_old_itimerval *value</td>
    </tr>
    <tr>
      <td>37</td>
      <td>alarm</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/alarm.2.en.html">alarm(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbalarm%5Cb%2F&type=code">sys_alarm</a></td>
      <td>%rdi: unsigned int seconds</td>
    </tr>
    <tr>
      <td>38</td>
      <td>setitimer</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setitimer.2.en.html">setitimer(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetitimer%5Cb%2F&type=code">sys_setitimer</a></td>
      <td>%rdi: int which<br>%rsi: struct __kernel_old_itimerval *value<br>%rdx: struct __kernel_old_itimerval *ovalue</td>
    </tr>
    <tr>
      <td>39</td>
      <td>getpid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getpid.2.en.html">getpid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetpid%5Cb%2F&type=code">sys_getpid</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>40</td>
      <td>sendfile</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sendfile.2.en.html">sendfile(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsendfile64%5Cb%2F&type=code">sys_sendfile64</a></td>
      <td>%rdi: int out_fd<br>%rsi: int in_fd<br>%rdx: loff_t *offset<br>%r10: size_t count</td>
    </tr>
    <tr>
      <td>41</td>
      <td>socket</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/socket.2.en.html">socket(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsocket%5Cb%2F&type=code">sys_socket</a></td>
      <td>%rdi: int<br>%rsi: int<br>%rdx: int</td>
    </tr>
    <tr>
      <td>42</td>
      <td>connect</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/connect.2.en.html">connect(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbconnect%5Cb%2F&type=code">sys_connect</a></td>
      <td>%rdi: int<br>%rsi: struct sockaddr *<br>%rdx: int</td>
    </tr>
    <tr>
      <td>43</td>
      <td>accept</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/accept.2.en.html">accept(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbaccept%5Cb%2F&type=code">sys_accept</a></td>
      <td>%rdi: int<br>%rsi: struct sockaddr *<br>%rdx: int *</td>
    </tr>
    <tr>
      <td>44</td>
      <td>sendto</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sendto.2.en.html">sendto(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsendto%5Cb%2F&type=code">sys_sendto</a></td>
      <td>%rdi: int<br>%rsi: void *<br>%rdx: size_t<br>%r10: unsigned<br>%r8: struct sockaddr *<br>%r9: int</td>
    </tr>
    <tr>
      <td>45</td>
      <td>recvfrom</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/recvfrom.2.en.html">recvfrom(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrecvfrom%5Cb%2F&type=code">sys_recvfrom</a></td>
      <td>%rdi: int<br>%rsi: void *<br>%rdx: size_t<br>%r10: unsigned<br>%r8: struct sockaddr *<br>%r9: int *</td>
    </tr>
    <tr>
      <td>46</td>
      <td>sendmsg</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sendmsg.2.en.html">sendmsg(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsendmsg%5Cb%2F&type=code">sys_sendmsg</a></td>
      <td>%rdi: int fd<br>%rsi: struct user_msghdr *msg<br>%rdx: unsigned flags</td>
    </tr>
    <tr>
      <td>47</td>
      <td>recvmsg</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/recvmsg.2.en.html">recvmsg(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrecvmsg%5Cb%2F&type=code">sys_recvmsg</a></td>
      <td>%rdi: int fd<br>%rsi: struct user_msghdr *msg<br>%rdx: unsigned flags</td>
    </tr>
    <tr>
      <td>48</td>
      <td>shutdown</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/shutdown.2.en.html">shutdown(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbshutdown%5Cb%2F&type=code">sys_shutdown</a></td>
      <td>%rdi: int<br>%rsi: int</td>
    </tr>
    <tr>
      <td>49</td>
      <td>bind</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/bind.2.en.html">bind(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbbind%5Cb%2F&type=code">sys_bind</a></td>
      <td>%rdi: int<br>%rsi: struct sockaddr *<br>%rdx: int</td>
    </tr>
    <tr>
      <td>50</td>
      <td>listen</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/listen.2.en.html">listen(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblisten%5Cb%2F&type=code">sys_listen</a></td>
      <td>%rdi: int<br>%rsi: int</td>
    </tr>
    <tr>
      <td>51</td>
      <td>getsockname</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getsockname.2.en.html">getsockname(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetsockname%5Cb%2F&type=code">sys_getsockname</a></td>
      <td>%rdi: int<br>%rsi: struct sockaddr *<br>%rdx: int *</td>
    </tr>
    <tr>
      <td>52</td>
      <td>getpeername</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getpeername.2.en.html">getpeername(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetpeername%5Cb%2F&type=code">sys_getpeername</a></td>
      <td>%rdi: int<br>%rsi: struct sockaddr *<br>%rdx: int *</td>
    </tr>
    <tr>
      <td>53</td>
      <td>socketpair</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/socketpair.2.en.html">socketpair(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsocketpair%5Cb%2F&type=code">sys_socketpair</a></td>
      <td>%rdi: int<br>%rsi: int<br>%rdx: int<br>%r10: int *</td>
    </tr>
    <tr>
      <td>54</td>
      <td>setsockopt</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setsockopt.2.en.html">setsockopt(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetsockopt%5Cb%2F&type=code">sys_setsockopt</a></td>
      <td>%rdi: int fd<br>%rsi: int level<br>%rdx: int optname<br>%r10: char *optval<br>%r8: int optlen</td>
    </tr>
    <tr>
      <td>55</td>
      <td>getsockopt</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getsockopt.2.en.html">getsockopt(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetsockopt%5Cb%2F&type=code">sys_getsockopt</a></td>
      <td>%rdi: int fd<br>%rsi: int level<br>%rdx: int optname<br>%r10: char *optval<br>%r8: int *optlen</td>
    </tr>
    <tr>
      <td>56</td>
      <td>clone</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/clone.2.en.html">clone(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbclone%5Cb%2F&type=code">sys_clone</a></td>
      <td>%rdi: unsigned long<br>%rsi: unsigned long<br>%rdx: int *<br>%r10: unsigned long<br>%r8: int *</td>
    </tr>
    <tr>
      <td>57</td>
      <td>fork</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fork.2.en.html">fork(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfork%5Cb%2F&type=code">sys_fork</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>58</td>
      <td>vfork</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/vfork.2.en.html">vfork(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbvfork%5Cb%2F&type=code">sys_vfork</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>59</td>
      <td>execve</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/execve.2.en.html">execve(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbexecve%5Cb%2F&type=code">sys_execve</a></td>
      <td>%rdi: const char *filename<br>%rsi: const char *const *argv<br>%rdx: const char *const *envp</td>
    </tr>
    <tr>
      <td>60</td>
      <td>exit</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/exit.2.en.html">exit(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbexit%5Cb%2F&type=code">sys_exit</a></td>
      <td>%rdi: int error_code</td>
    </tr>
    <tr>
      <td>61</td>
      <td>wait4</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/wait4.2.en.html">wait4(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbwait4%5Cb%2F&type=code">sys_wait4</a></td>
      <td>%rdi: pid_t pid<br>%rsi: int *stat_addr<br>%rdx: int options<br>%r10: struct rusage *ru</td>
    </tr>
    <tr>
      <td>62</td>
      <td>kill</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/kill.2.en.html">kill(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbkill%5Cb%2F&type=code">sys_kill</a></td>
      <td>%rdi: pid_t pid<br>%rsi: int sig</td>
    </tr>
    <tr>
      <td>63</td>
      <td>uname</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/uname.2.en.html">uname(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbnewuname%5Cb%2F&type=code">sys_newuname</a></td>
      <td>%rdi: struct new_utsname *name</td>
    </tr>
    <tr>
      <td>64</td>
      <td>semget</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/semget.2.en.html">semget(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsemget%5Cb%2F&type=code">sys_semget</a></td>
      <td>%rdi: key_t key<br>%rsi: int nsems<br>%rdx: int semflg</td>
    </tr>
    <tr>
      <td>65</td>
      <td>semop</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/semop.2.en.html">semop(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsemop%5Cb%2F&type=code">sys_semop</a></td>
      <td>%rdi: int semid<br>%rsi: struct sembuf *sops<br>%rdx: unsigned nsops</td>
    </tr>
    <tr>
      <td>66</td>
      <td>semctl</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/semctl.2.en.html">semctl(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsemctl%5Cb%2F&type=code">sys_semctl</a></td>
      <td>%rdi: int semid<br>%rsi: int semnum<br>%rdx: int cmd<br>%r10: unsigned long arg</td>
    </tr>
    <tr>
      <td>67</td>
      <td>shmdt</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/shmdt.2.en.html">shmdt(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbshmdt%5Cb%2F&type=code">sys_shmdt</a></td>
      <td>%rdi: char *shmaddr</td>
    </tr>
    <tr>
      <td>68</td>
      <td>msgget</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/msgget.2.en.html">msgget(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmsgget%5Cb%2F&type=code">sys_msgget</a></td>
      <td>%rdi: key_t key<br>%rsi: int msgflg</td>
    </tr>
    <tr>
      <td>69</td>
      <td>msgsnd</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/msgsnd.2.en.html">msgsnd(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmsgsnd%5Cb%2F&type=code">sys_msgsnd</a></td>
      <td>%rdi: int msqid<br>%rsi: struct msgbuf *msgp<br>%rdx: size_t msgsz<br>%r10: int msgflg</td>
    </tr>
    <tr>
      <td>70</td>
      <td>msgrcv</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/msgrcv.2.en.html">msgrcv(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmsgrcv%5Cb%2F&type=code">sys_msgrcv</a></td>
      <td>%rdi: int msqid<br>%rsi: struct msgbuf *msgp<br>%rdx: size_t msgsz<br>%r10: long msgtyp<br>%r8: int msgflg</td>
    </tr>
    <tr>
      <td>71</td>
      <td>msgctl</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/msgctl.2.en.html">msgctl(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmsgctl%5Cb%2F&type=code">sys_msgctl</a></td>
      <td>%rdi: int msqid<br>%rsi: int cmd<br>%rdx: struct msqid_ds *buf</td>
    </tr>
    <tr>
      <td>72</td>
      <td>fcntl</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fcntl.2.en.html">fcntl(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfcntl%5Cb%2F&type=code">sys_fcntl</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: unsigned int cmd<br>%rdx: unsigned long arg</td>
    </tr>
    <tr>
      <td>73</td>
      <td>flock</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/flock.2.en.html">flock(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbflock%5Cb%2F&type=code">sys_flock</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: unsigned int cmd</td>
    </tr>
    <tr>
      <td>74</td>
      <td>fsync</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fsync.2.en.html">fsync(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfsync%5Cb%2F&type=code">sys_fsync</a></td>
      <td>%rdi: unsigned int fd</td>
    </tr>
    <tr>
      <td>75</td>
      <td>fdatasync</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fdatasync.2.en.html">fdatasync(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfdatasync%5Cb%2F&type=code">sys_fdatasync</a></td>
      <td>%rdi: unsigned int fd</td>
    </tr>
    <tr>
      <td>76</td>
      <td>truncate</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/truncate.2.en.html">truncate(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbtruncate%5Cb%2F&type=code">sys_truncate</a></td>
      <td>%rdi: const char *path<br>%rsi: long length</td>
    </tr>
    <tr>
      <td>77</td>
      <td>ftruncate</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/ftruncate.2.en.html">ftruncate(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbftruncate%5Cb%2F&type=code">sys_ftruncate</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: off_t length</td>
    </tr>
    <tr>
      <td>78</td>
      <td>getdents</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getdents.2.en.html">getdents(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetdents%5Cb%2F&type=code">sys_getdents</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: struct linux_dirent *dirent<br>%rdx: unsigned int count</td>
    </tr>
    <tr>
      <td>79</td>
      <td>getcwd</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getcwd.2.en.html">getcwd(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetcwd%5Cb%2F&type=code">sys_getcwd</a></td>
      <td>%rdi: char *buf<br>%rsi: unsigned long size</td>
    </tr>
    <tr>
      <td>80</td>
      <td>chdir</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/chdir.2.en.html">chdir(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbchdir%5Cb%2F&type=code">sys_chdir</a></td>
      <td>%rdi: const char *filename</td>
    </tr>
    <tr>
      <td>81</td>
      <td>fchdir</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fchdir.2.en.html">fchdir(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfchdir%5Cb%2F&type=code">sys_fchdir</a></td>
      <td>%rdi: unsigned int fd</td>
    </tr>
    <tr>
      <td>82</td>
      <td>rename</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/rename.2.en.html">rename(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrename%5Cb%2F&type=code">sys_rename</a></td>
      <td>%rdi: const char *oldname<br>%rsi: const char *newname</td>
    </tr>
    <tr>
      <td>83</td>
      <td>mkdir</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mkdir.2.en.html">mkdir(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmkdir%5Cb%2F&type=code">sys_mkdir</a></td>
      <td>%rdi: const char *pathname<br>%rsi: umode_t mode</td>
    </tr>
    <tr>
      <td>84</td>
      <td>rmdir</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/rmdir.2.en.html">rmdir(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrmdir%5Cb%2F&type=code">sys_rmdir</a></td>
      <td>%rdi: const char *pathname</td>
    </tr>
    <tr>
      <td>85</td>
      <td>creat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/creat.2.en.html">creat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbcreat%5Cb%2F&type=code">sys_creat</a></td>
      <td>%rdi: const char *pathname<br>%rsi: umode_t mode</td>
    </tr>
    <tr>
      <td>86</td>
      <td>link</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/link.2.en.html">link(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblink%5Cb%2F&type=code">sys_link</a></td>
      <td>%rdi: const char *oldname<br>%rsi: const char *newname</td>
    </tr>
    <tr>
      <td>87</td>
      <td>unlink</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/unlink.2.en.html">unlink(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbunlink%5Cb%2F&type=code">sys_unlink</a></td>
      <td>%rdi: const char *pathname</td>
    </tr>
    <tr>
      <td>88</td>
      <td>symlink</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/symlink.2.en.html">symlink(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsymlink%5Cb%2F&type=code">sys_symlink</a></td>
      <td>%rdi: const char *old<br>%rsi: const char *new</td>
    </tr>
    <tr>
      <td>89</td>
      <td>readlink</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/readlink.2.en.html">readlink(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbreadlink%5Cb%2F&type=code">sys_readlink</a></td>
      <td>%rdi: const char *path<br>%rsi: char *buf<br>%rdx: int bufsiz</td>
    </tr>
    <tr>
      <td>90</td>
      <td>chmod</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/chmod.2.en.html">chmod(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbchmod%5Cb%2F&type=code">sys_chmod</a></td>
      <td>%rdi: const char *filename<br>%rsi: umode_t mode</td>
    </tr>
    <tr>
      <td>91</td>
      <td>fchmod</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fchmod.2.en.html">fchmod(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfchmod%5Cb%2F&type=code">sys_fchmod</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: umode_t mode</td>
    </tr>
    <tr>
      <td>92</td>
      <td>chown</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/chown.2.en.html">chown(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbchown%5Cb%2F&type=code">sys_chown</a></td>
      <td>%rdi: const char *filename<br>%rsi: uid_t user<br>%rdx: gid_t group</td>
    </tr>
    <tr>
      <td>93</td>
      <td>fchown</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fchown.2.en.html">fchown(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfchown%5Cb%2F&type=code">sys_fchown</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: uid_t user<br>%rdx: gid_t group</td>
    </tr>
    <tr>
      <td>94</td>
      <td>lchown</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/lchown.2.en.html">lchown(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblchown%5Cb%2F&type=code">sys_lchown</a></td>
      <td>%rdi: const char *filename<br>%rsi: uid_t user<br>%rdx: gid_t group</td>
    </tr>
    <tr>
      <td>95</td>
      <td>umask</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/umask.2.en.html">umask(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbumask%5Cb%2F&type=code">sys_umask</a></td>
      <td>%rdi: int mask</td>
    </tr>
    <tr>
      <td>96</td>
      <td>gettimeofday</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/gettimeofday.2.en.html">gettimeofday(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgettimeofday%5Cb%2F&type=code">sys_gettimeofday</a></td>
      <td>%rdi: struct __kernel_old_timeval *tv<br>%rsi: struct timezone *tz</td>
    </tr>
    <tr>
      <td>97</td>
      <td>getrlimit</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getrlimit.2.en.html">getrlimit(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetrlimit%5Cb%2F&type=code">sys_getrlimit</a></td>
      <td>%rdi: unsigned int resource<br>%rsi: struct rlimit *rlim</td>
    </tr>
    <tr>
      <td>98</td>
      <td>getrusage</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getrusage.2.en.html">getrusage(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetrusage%5Cb%2F&type=code">sys_getrusage</a></td>
      <td>%rdi: int who<br>%rsi: struct rusage *ru</td>
    </tr>
    <tr>
      <td>99</td>
      <td>sysinfo</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sysinfo.2.en.html">sysinfo(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsysinfo%5Cb%2F&type=code">sys_sysinfo</a></td>
      <td>%rdi: struct sysinfo *info</td>
    </tr>
    <tr>
      <td>100</td>
      <td>times</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/times.2.en.html">times(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbtimes%5Cb%2F&type=code">sys_times</a></td>
      <td>%rdi: struct tms *tbuf</td>
    </tr>
    <tr>
      <td>101</td>
      <td>ptrace</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/ptrace.2.en.html">ptrace(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbptrace%5Cb%2F&type=code">sys_ptrace</a></td>
      <td>%rdi: long request<br>%rsi: long pid<br>%rdx: unsigned long addr<br>%r10: unsigned long data</td>
    </tr>
    <tr>
      <td>102</td>
      <td>getuid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getuid.2.en.html">getuid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetuid%5Cb%2F&type=code">sys_getuid</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>103</td>
      <td>syslog</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/syslog.2.en.html">syslog(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsyslog%5Cb%2F&type=code">sys_syslog</a></td>
      <td>%rdi: int type<br>%rsi: char *buf<br>%rdx: int len</td>
    </tr>
    <tr>
      <td>104</td>
      <td>getgid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getgid.2.en.html">getgid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetgid%5Cb%2F&type=code">sys_getgid</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>105</td>
      <td>setuid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setuid.2.en.html">setuid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetuid%5Cb%2F&type=code">sys_setuid</a></td>
      <td>%rdi: uid_t uid</td>
    </tr>
    <tr>
      <td>106</td>
      <td>setgid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setgid.2.en.html">setgid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetgid%5Cb%2F&type=code">sys_setgid</a></td>
      <td>%rdi: gid_t gid</td>
    </tr>
    <tr>
      <td>107</td>
      <td>geteuid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/geteuid.2.en.html">geteuid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgeteuid%5Cb%2F&type=code">sys_geteuid</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>108</td>
      <td>getegid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getegid.2.en.html">getegid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetegid%5Cb%2F&type=code">sys_getegid</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>109</td>
      <td>setpgid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setpgid.2.en.html">setpgid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetpgid%5Cb%2F&type=code">sys_setpgid</a></td>
      <td>%rdi: pid_t pid<br>%rsi: pid_t pgid</td>
    </tr>
    <tr>
      <td>110</td>
      <td>getppid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getppid.2.en.html">getppid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetppid%5Cb%2F&type=code">sys_getppid</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>111</td>
      <td>getpgrp</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getpgrp.2.en.html">getpgrp(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetpgrp%5Cb%2F&type=code">sys_getpgrp</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>112</td>
      <td>setsid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setsid.2.en.html">setsid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetsid%5Cb%2F&type=code">sys_setsid</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>113</td>
      <td>setreuid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setreuid.2.en.html">setreuid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetreuid%5Cb%2F&type=code">sys_setreuid</a></td>
      <td>%rdi: uid_t ruid<br>%rsi: uid_t euid</td>
    </tr>
    <tr>
      <td>114</td>
      <td>setregid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setregid.2.en.html">setregid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetregid%5Cb%2F&type=code">sys_setregid</a></td>
      <td>%rdi: gid_t rgid<br>%rsi: gid_t egid</td>
    </tr>
    <tr>
      <td>115</td>
      <td>getgroups</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getgroups.2.en.html">getgroups(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetgroups%5Cb%2F&type=code">sys_getgroups</a></td>
      <td>%rdi: int gidsetsize<br>%rsi: gid_t *grouplist</td>
    </tr>
    <tr>
      <td>116</td>
      <td>setgroups</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setgroups.2.en.html">setgroups(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetgroups%5Cb%2F&type=code">sys_setgroups</a></td>
      <td>%rdi: int gidsetsize<br>%rsi: gid_t *grouplist</td>
    </tr>
    <tr>
      <td>117</td>
      <td>setresuid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setresuid.2.en.html">setresuid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetresuid%5Cb%2F&type=code">sys_setresuid</a></td>
      <td>%rdi: uid_t ruid<br>%rsi: uid_t euid<br>%rdx: uid_t suid</td>
    </tr>
    <tr>
      <td>118</td>
      <td>getresuid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getresuid.2.en.html">getresuid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetresuid%5Cb%2F&type=code">sys_getresuid</a></td>
      <td>%rdi: uid_t *ruid<br>%rsi: uid_t *euid<br>%rdx: uid_t *suid</td>
    </tr>
    <tr>
      <td>119</td>
      <td>setresgid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setresgid.2.en.html">setresgid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetresgid%5Cb%2F&type=code">sys_setresgid</a></td>
      <td>%rdi: gid_t rgid<br>%rsi: gid_t egid<br>%rdx: gid_t sgid</td>
    </tr>
    <tr>
      <td>120</td>
      <td>getresgid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getresgid.2.en.html">getresgid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetresgid%5Cb%2F&type=code">sys_getresgid</a></td>
      <td>%rdi: gid_t *rgid<br>%rsi: gid_t *egid<br>%rdx: gid_t *sgid</td>
    </tr>
    <tr>
      <td>121</td>
      <td>getpgid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getpgid.2.en.html">getpgid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetpgid%5Cb%2F&type=code">sys_getpgid</a></td>
      <td>%rdi: pid_t pid</td>
    </tr>
    <tr>
      <td>122</td>
      <td>setfsuid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setfsuid.2.en.html">setfsuid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetfsuid%5Cb%2F&type=code">sys_setfsuid</a></td>
      <td>%rdi: uid_t uid</td>
    </tr>
    <tr>
      <td>123</td>
      <td>setfsgid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setfsgid.2.en.html">setfsgid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetfsgid%5Cb%2F&type=code">sys_setfsgid</a></td>
      <td>%rdi: gid_t gid</td>
    </tr>
    <tr>
      <td>124</td>
      <td>getsid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getsid.2.en.html">getsid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetsid%5Cb%2F&type=code">sys_getsid</a></td>
      <td>%rdi: pid_t pid</td>
    </tr>
    <tr>
      <td>125</td>
      <td>capget</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/capget.2.en.html">capget(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbcapget%5Cb%2F&type=code">sys_capget</a></td>
      <td>%rdi: cap_user_header_t header<br>%rsi: cap_user_data_t dataptr</td>
    </tr>
    <tr>
      <td>126</td>
      <td>capset</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/capset.2.en.html">capset(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbcapset%5Cb%2F&type=code">sys_capset</a></td>
      <td>%rdi: cap_user_header_t header<br>%rsi: const cap_user_data_t data</td>
    </tr>
    <tr>
      <td>127</td>
      <td>rt_sigpending</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/rt_sigpending.2.en.html">rt_sigpending(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrt_sigpending%5Cb%2F&type=code">sys_rt_sigpending</a></td>
      <td>%rdi: sigset_t *set<br>%rsi: size_t sigsetsize</td>
    </tr>
    <tr>
      <td>128</td>
      <td>rt_sigtimedwait</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/rt_sigtimedwait.2.en.html">rt_sigtimedwait(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrt_sigtimedwait%5Cb%2F&type=code">sys_rt_sigtimedwait</a></td>
      <td>%rdi: const sigset_t *uthese<br>%rsi: siginfo_t *uinfo<br>%rdx: const struct __kernel_timespec *uts<br>%r10: size_t sigsetsize</td>
    </tr>
    <tr>
      <td>129</td>
      <td>rt_sigqueueinfo</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/rt_sigqueueinfo.2.en.html">rt_sigqueueinfo(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrt_sigqueueinfo%5Cb%2F&type=code">sys_rt_sigqueueinfo</a></td>
      <td>%rdi: pid_t pid<br>%rsi: int sig<br>%rdx: siginfo_t *uinfo</td>
    </tr>
    <tr>
      <td>130</td>
      <td>rt_sigsuspend</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/rt_sigsuspend.2.en.html">rt_sigsuspend(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrt_sigsuspend%5Cb%2F&type=code">sys_rt_sigsuspend</a></td>
      <td>%rdi: sigset_t *unewset<br>%rsi: size_t sigsetsize</td>
    </tr>
    <tr>
      <td>131</td>
      <td>sigaltstack</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sigaltstack.2.en.html">sigaltstack(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsigaltstack%5Cb%2F&type=code">sys_sigaltstack</a></td>
      <td>%rdi: const struct sigaltstack *uss<br>%rsi: struct sigaltstack *uoss</td>
    </tr>
    <tr>
      <td>132</td>
      <td>utime</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/utime.2.en.html">utime(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbutime%5Cb%2F&type=code">sys_utime</a></td>
      <td>%rdi: char *filename<br>%rsi: struct utimbuf *times</td>
    </tr>
    <tr>
      <td>133</td>
      <td>mknod</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mknod.2.en.html">mknod(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmknod%5Cb%2F&type=code">sys_mknod</a></td>
      <td>%rdi: const char *filename<br>%rsi: umode_t mode<br>%rdx: unsigned dev</td>
    </tr>
    <tr>
      <td>134</td>
      <td>uselib</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/uselib.2.en.html">uselib(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>135</td>
      <td>personality</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/personality.2.en.html">personality(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpersonality%5Cb%2F&type=code">sys_personality</a></td>
      <td>%rdi: unsigned int personality</td>
    </tr>
    <tr>
      <td>136</td>
      <td>ustat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/ustat.2.en.html">ustat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbustat%5Cb%2F&type=code">sys_ustat</a></td>
      <td>%rdi: unsigned dev<br>%rsi: struct ustat *ubuf</td>
    </tr>
    <tr>
      <td>137</td>
      <td>statfs</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/statfs.2.en.html">statfs(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbstatfs%5Cb%2F&type=code">sys_statfs</a></td>
      <td>%rdi: const char * path<br>%rsi: struct statfs *buf</td>
    </tr>
    <tr>
      <td>138</td>
      <td>fstatfs</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fstatfs.2.en.html">fstatfs(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfstatfs%5Cb%2F&type=code">sys_fstatfs</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: struct statfs *buf</td>
    </tr>
    <tr>
      <td>139</td>
      <td>sysfs</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sysfs.2.en.html">sysfs(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsysfs%5Cb%2F&type=code">sys_sysfs</a></td>
      <td>%rdi: int option<br>%rsi: unsigned long arg1<br>%rdx: unsigned long arg2</td>
    </tr>
    <tr>
      <td>140</td>
      <td>getpriority</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getpriority.2.en.html">getpriority(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetpriority%5Cb%2F&type=code">sys_getpriority</a></td>
      <td>%rdi: int which<br>%rsi: int who</td>
    </tr>
    <tr>
      <td>141</td>
      <td>setpriority</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setpriority.2.en.html">setpriority(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetpriority%5Cb%2F&type=code">sys_setpriority</a></td>
      <td>%rdi: int which<br>%rsi: int who<br>%rdx: int niceval</td>
    </tr>
    <tr>
      <td>142</td>
      <td>sched_setparam</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sched_setparam.2.en.html">sched_setparam(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsched_setparam%5Cb%2F&type=code">sys_sched_setparam</a></td>
      <td>%rdi: pid_t pid<br>%rsi: struct sched_param *param</td>
    </tr>
    <tr>
      <td>143</td>
      <td>sched_getparam</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sched_getparam.2.en.html">sched_getparam(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsched_getparam%5Cb%2F&type=code">sys_sched_getparam</a></td>
      <td>%rdi: pid_t pid<br>%rsi: struct sched_param *param</td>
    </tr>
    <tr>
      <td>144</td>
      <td>sched_setscheduler</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sched_setscheduler.2.en.html">sched_setscheduler(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsched_setscheduler%5Cb%2F&type=code">sys_sched_setscheduler</a></td>
      <td>%rdi: pid_t pid<br>%rsi: int policy<br>%rdx: struct sched_param *param</td>
    </tr>
    <tr>
      <td>145</td>
      <td>sched_getscheduler</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sched_getscheduler.2.en.html">sched_getscheduler(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsched_getscheduler%5Cb%2F&type=code">sys_sched_getscheduler</a></td>
      <td>%rdi: pid_t pid</td>
    </tr>
    <tr>
      <td>146</td>
      <td>sched_get_priority_max</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sched_get_priority_max.2.en.html">sched_get_priority_max(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsched_get_priority_max%5Cb%2F&type=code">sys_sched_get_priority_max</a></td>
      <td>%rdi: int policy</td>
    </tr>
    <tr>
      <td>147</td>
      <td>sched_get_priority_min</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sched_get_priority_min.2.en.html">sched_get_priority_min(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsched_get_priority_min%5Cb%2F&type=code">sys_sched_get_priority_min</a></td>
      <td>%rdi: int policy</td>
    </tr>
    <tr>
      <td>148</td>
      <td>sched_rr_get_interval</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sched_rr_get_interval.2.en.html">sched_rr_get_interval(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsched_rr_get_interval%5Cb%2F&type=code">sys_sched_rr_get_interval</a></td>
      <td>%rdi: pid_t pid<br>%rsi: struct __kernel_timespec *interval</td>
    </tr>
    <tr>
      <td>149</td>
      <td>mlock</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mlock.2.en.html">mlock(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmlock%5Cb%2F&type=code">sys_mlock</a></td>
      <td>%rdi: unsigned long start<br>%rsi: size_t len</td>
    </tr>
    <tr>
      <td>150</td>
      <td>munlock</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/munlock.2.en.html">munlock(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmunlock%5Cb%2F&type=code">sys_munlock</a></td>
      <td>%rdi: unsigned long start<br>%rsi: size_t len</td>
    </tr>
    <tr>
      <td>151</td>
      <td>mlockall</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mlockall.2.en.html">mlockall(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmlockall%5Cb%2F&type=code">sys_mlockall</a></td>
      <td>%rdi: int flags</td>
    </tr>
    <tr>
      <td>152</td>
      <td>munlockall</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/munlockall.2.en.html">munlockall(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmunlockall%5Cb%2F&type=code">sys_munlockall</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>153</td>
      <td>vhangup</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/vhangup.2.en.html">vhangup(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbvhangup%5Cb%2F&type=code">sys_vhangup</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>154</td>
      <td>modify_ldt</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/modify_ldt.2.en.html">modify_ldt(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmodify_ldt%5Cb%2F&type=code">sys_modify_ldt</a></td>
      <td>%rdi: int func<br>%rsi: void *ptr<br>%rdx: unsigned long bytecount</td>
    </tr>
    <tr>
      <td>155</td>
      <td>pivot_root</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pivot_root.2.en.html">pivot_root(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpivot_root%5Cb%2F&type=code">sys_pivot_root</a></td>
      <td>%rdi: const char *new_root<br>%rsi: const char *put_old</td>
    </tr>
    <tr>
      <td>156</td>
      <td>_sysctl</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/_sysctl.2.en.html">_sysctl(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbni_syscall%5Cb%2F&type=code">sys_ni_syscall</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>157</td>
      <td>prctl</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/prctl.2.en.html">prctl(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbprctl%5Cb%2F&type=code">sys_prctl</a></td>
      <td>%rdi: int option<br>%rsi: unsigned long arg2<br>%rdx: unsigned long arg3<br>%r10: unsigned long arg4<br>%r8: unsigned long arg5</td>
    </tr>
    <tr>
      <td>158</td>
      <td>arch_prctl</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/arch_prctl.2.en.html">arch_prctl(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbarch_prctl%5Cb%2F&type=code">sys_arch_prctl</a></td>
      <td>%rdi: int option<br>%rsi: unsigned long arg2</td>
    </tr>
    <tr>
      <td>159</td>
      <td>adjtimex</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/adjtimex.2.en.html">adjtimex(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbadjtimex%5Cb%2F&type=code">sys_adjtimex</a></td>
      <td>%rdi: struct __kernel_timex *txc_p</td>
    </tr>
    <tr>
      <td>160</td>
      <td>setrlimit</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setrlimit.2.en.html">setrlimit(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetrlimit%5Cb%2F&type=code">sys_setrlimit</a></td>
      <td>%rdi: unsigned int resource<br>%rsi: struct rlimit *rlim</td>
    </tr>
    <tr>
      <td>161</td>
      <td>chroot</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/chroot.2.en.html">chroot(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbchroot%5Cb%2F&type=code">sys_chroot</a></td>
      <td>%rdi: const char *filename</td>
    </tr>
    <tr>
      <td>162</td>
      <td>sync</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sync.2.en.html">sync(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsync%5Cb%2F&type=code">sys_sync</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>163</td>
      <td>acct</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/acct.2.en.html">acct(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbacct%5Cb%2F&type=code">sys_acct</a></td>
      <td>%rdi: const char *name</td>
    </tr>
    <tr>
      <td>164</td>
      <td>settimeofday</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/settimeofday.2.en.html">settimeofday(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsettimeofday%5Cb%2F&type=code">sys_settimeofday</a></td>
      <td>%rdi: struct __kernel_old_timeval *tv<br>%rsi: struct timezone *tz</td>
    </tr>
    <tr>
      <td>165</td>
      <td>mount</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mount.2.en.html">mount(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmount%5Cb%2F&type=code">sys_mount</a></td>
      <td>%rdi: char *dev_name<br>%rsi: char *dir_name<br>%rdx: char *type<br>%r10: unsigned long flags<br>%r8: void *data</td>
    </tr>
    <tr>
      <td>166</td>
      <td>umount2</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/umount2.2.en.html">umount2(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbumount%5Cb%2F&type=code">sys_umount</a></td>
      <td>%rdi: char *name<br>%rsi: int flags</td>
    </tr>
    <tr>
      <td>167</td>
      <td>swapon</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/swapon.2.en.html">swapon(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbswapon%5Cb%2F&type=code">sys_swapon</a></td>
      <td>%rdi: const char *specialfile<br>%rsi: int swap_flags</td>
    </tr>
    <tr>
      <td>168</td>
      <td>swapoff</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/swapoff.2.en.html">swapoff(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbswapoff%5Cb%2F&type=code">sys_swapoff</a></td>
      <td>%rdi: const char *specialfile</td>
    </tr>
    <tr>
      <td>169</td>
      <td>reboot</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/reboot.2.en.html">reboot(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbreboot%5Cb%2F&type=code">sys_reboot</a></td>
      <td>%rdi: int magic1<br>%rsi: int magic2<br>%rdx: unsigned int cmd<br>%r10: void *arg</td>
    </tr>
    <tr>
      <td>170</td>
      <td>sethostname</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sethostname.2.en.html">sethostname(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsethostname%5Cb%2F&type=code">sys_sethostname</a></td>
      <td>%rdi: char *name<br>%rsi: int len</td>
    </tr>
    <tr>
      <td>171</td>
      <td>setdomainname</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setdomainname.2.en.html">setdomainname(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetdomainname%5Cb%2F&type=code">sys_setdomainname</a></td>
      <td>%rdi: char *name<br>%rsi: int len</td>
    </tr>
    <tr>
      <td>172</td>
      <td>iopl</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/iopl.2.en.html">iopl(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbiopl%5Cb%2F&type=code">sys_iopl</a></td>
      <td>%rdi: unsigned int level</td>
    </tr>
    <tr>
      <td>173</td>
      <td>ioperm</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/ioperm.2.en.html">ioperm(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbioperm%5Cb%2F&type=code">sys_ioperm</a></td>
      <td>%rdi: unsigned long from<br>%rsi: unsigned long num<br>%rdx: int on</td>
    </tr>
    <tr>
      <td>174</td>
      <td>create_module</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/create_module.2.en.html">create_module(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>175</td>
      <td>init_module</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/init_module.2.en.html">init_module(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbinit_module%5Cb%2F&type=code">sys_init_module</a></td>
      <td>%rdi: void *umod<br>%rsi: unsigned long len<br>%rdx: const char *uargs</td>
    </tr>
    <tr>
      <td>176</td>
      <td>delete_module</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/delete_module.2.en.html">delete_module(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbdelete_module%5Cb%2F&type=code">sys_delete_module</a></td>
      <td>%rdi: const char *name_user<br>%rsi: unsigned int flags</td>
    </tr>
    <tr>
      <td>177</td>
      <td>get_kernel_syms</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/get_kernel_syms.2.en.html">get_kernel_syms(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>178</td>
      <td>query_module</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/query_module.2.en.html">query_module(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>179</td>
      <td>quotactl</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/quotactl.2.en.html">quotactl(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbquotactl%5Cb%2F&type=code">sys_quotactl</a></td>
      <td>%rdi: unsigned int cmd<br>%rsi: const char *special<br>%rdx: qid_t id<br>%r10: void *addr</td>
    </tr>
    <tr>
      <td>180</td>
      <td>nfsservctl</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/nfsservctl.2.en.html">nfsservctl(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>181</td>
      <td>getpmsg</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getpmsg.2.en.html">getpmsg(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>182</td>
      <td>putpmsg</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/putpmsg.2.en.html">putpmsg(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>183</td>
      <td>afs_syscall</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/afs_syscall.2.en.html">afs_syscall(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>184</td>
      <td>tuxcall</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/tuxcall.2.en.html">tuxcall(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>185</td>
      <td>security</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/security.2.en.html">security(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>186</td>
      <td>gettid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/gettid.2.en.html">gettid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgettid%5Cb%2F&type=code">sys_gettid</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>187</td>
      <td>readahead</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/readahead.2.en.html">readahead(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbreadahead%5Cb%2F&type=code">sys_readahead</a></td>
      <td>%rdi: int fd<br>%rsi: loff_t offset<br>%rdx: size_t count</td>
    </tr>
    <tr>
      <td>188</td>
      <td>setxattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setxattr.2.en.html">setxattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetxattr%5Cb%2F&type=code">sys_setxattr</a></td>
      <td>%rdi: const char *path<br>%rsi: const char *name<br>%rdx: const void *value<br>%r10: size_t size<br>%r8: int flags</td>
    </tr>
    <tr>
      <td>189</td>
      <td>lsetxattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/lsetxattr.2.en.html">lsetxattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblsetxattr%5Cb%2F&type=code">sys_lsetxattr</a></td>
      <td>%rdi: const char *path<br>%rsi: const char *name<br>%rdx: const void *value<br>%r10: size_t size<br>%r8: int flags</td>
    </tr>
    <tr>
      <td>190</td>
      <td>fsetxattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fsetxattr.2.en.html">fsetxattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfsetxattr%5Cb%2F&type=code">sys_fsetxattr</a></td>
      <td>%rdi: int fd<br>%rsi: const char *name<br>%rdx: const void *value<br>%r10: size_t size<br>%r8: int flags</td>
    </tr>
    <tr>
      <td>191</td>
      <td>getxattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getxattr.2.en.html">getxattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetxattr%5Cb%2F&type=code">sys_getxattr</a></td>
      <td>%rdi: const char *path<br>%rsi: const char *name<br>%rdx: void *value<br>%r10: size_t size</td>
    </tr>
    <tr>
      <td>192</td>
      <td>lgetxattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/lgetxattr.2.en.html">lgetxattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblgetxattr%5Cb%2F&type=code">sys_lgetxattr</a></td>
      <td>%rdi: const char *path<br>%rsi: const char *name<br>%rdx: void *value<br>%r10: size_t size</td>
    </tr>
    <tr>
      <td>193</td>
      <td>fgetxattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fgetxattr.2.en.html">fgetxattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfgetxattr%5Cb%2F&type=code">sys_fgetxattr</a></td>
      <td>%rdi: int fd<br>%rsi: const char *name<br>%rdx: void *value<br>%r10: size_t size</td>
    </tr>
    <tr>
      <td>194</td>
      <td>listxattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/listxattr.2.en.html">listxattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblistxattr%5Cb%2F&type=code">sys_listxattr</a></td>
      <td>%rdi: const char *path<br>%rsi: char *list<br>%rdx: size_t size</td>
    </tr>
    <tr>
      <td>195</td>
      <td>llistxattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/llistxattr.2.en.html">llistxattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbllistxattr%5Cb%2F&type=code">sys_llistxattr</a></td>
      <td>%rdi: const char *path<br>%rsi: char *list<br>%rdx: size_t size</td>
    </tr>
    <tr>
      <td>196</td>
      <td>flistxattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/flistxattr.2.en.html">flistxattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbflistxattr%5Cb%2F&type=code">sys_flistxattr</a></td>
      <td>%rdi: int fd<br>%rsi: char *list<br>%rdx: size_t size</td>
    </tr>
    <tr>
      <td>197</td>
      <td>removexattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/removexattr.2.en.html">removexattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbremovexattr%5Cb%2F&type=code">sys_removexattr</a></td>
      <td>%rdi: const char *path<br>%rsi: const char *name</td>
    </tr>
    <tr>
      <td>198</td>
      <td>lremovexattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/lremovexattr.2.en.html">lremovexattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblremovexattr%5Cb%2F&type=code">sys_lremovexattr</a></td>
      <td>%rdi: const char *path<br>%rsi: const char *name</td>
    </tr>
    <tr>
      <td>199</td>
      <td>fremovexattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fremovexattr.2.en.html">fremovexattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfremovexattr%5Cb%2F&type=code">sys_fremovexattr</a></td>
      <td>%rdi: int fd<br>%rsi: const char *name</td>
    </tr>
    <tr>
      <td>200</td>
      <td>tkill</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/tkill.2.en.html">tkill(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbtkill%5Cb%2F&type=code">sys_tkill</a></td>
      <td>%rdi: pid_t pid<br>%rsi: int sig</td>
    </tr>
    <tr>
      <td>201</td>
      <td>time</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/time.2.en.html">time(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbtime%5Cb%2F&type=code">sys_time</a></td>
      <td>%rdi: __kernel_old_time_t *tloc</td>
    </tr>
    <tr>
      <td>202</td>
      <td>futex</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/futex.2.en.html">futex(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfutex%5Cb%2F&type=code">sys_futex</a></td>
      <td>%rdi: u32 *uaddr<br>%rsi: int op<br>%rdx: u32 val<br>%r10: const struct __kernel_timespec *utime<br>%r8: u32 *uaddr2<br>%r9: u32 val3</td>
    </tr>
    <tr>
      <td>203</td>
      <td>sched_setaffinity</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sched_setaffinity.2.en.html">sched_setaffinity(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsched_setaffinity%5Cb%2F&type=code">sys_sched_setaffinity</a></td>
      <td>%rdi: pid_t pid<br>%rsi: unsigned int len<br>%rdx: unsigned long *user_mask_ptr</td>
    </tr>
    <tr>
      <td>204</td>
      <td>sched_getaffinity</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sched_getaffinity.2.en.html">sched_getaffinity(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsched_getaffinity%5Cb%2F&type=code">sys_sched_getaffinity</a></td>
      <td>%rdi: pid_t pid<br>%rsi: unsigned int len<br>%rdx: unsigned long *user_mask_ptr</td>
    </tr>
    <tr>
      <td>205</td>
      <td>set_thread_area</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/set_thread_area.2.en.html">set_thread_area(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>206</td>
      <td>io_setup</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/io_setup.2.en.html">io_setup(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbio_setup%5Cb%2F&type=code">sys_io_setup</a></td>
      <td>%rdi: unsigned nr_reqs<br>%rsi: aio_context_t *ctx</td>
    </tr>
    <tr>
      <td>207</td>
      <td>io_destroy</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/io_destroy.2.en.html">io_destroy(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbio_destroy%5Cb%2F&type=code">sys_io_destroy</a></td>
      <td>%rdi: aio_context_t ctx</td>
    </tr>
    <tr>
      <td>208</td>
      <td>io_getevents</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/io_getevents.2.en.html">io_getevents(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbio_getevents%5Cb%2F&type=code">sys_io_getevents</a></td>
      <td>%rdi: aio_context_t ctx_id<br>%rsi: long min_nr<br>%rdx: long nr<br>%r10: struct io_event *events<br>%r8: struct __kernel_timespec *timeout</td>
    </tr>
    <tr>
      <td>209</td>
      <td>io_submit</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/io_submit.2.en.html">io_submit(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbio_submit%5Cb%2F&type=code">sys_io_submit</a></td>
      <td>%rdi: aio_context_t<br>%rsi: long<br>%rdx: struct iocb * *</td>
    </tr>
    <tr>
      <td>210</td>
      <td>io_cancel</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/io_cancel.2.en.html">io_cancel(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbio_cancel%5Cb%2F&type=code">sys_io_cancel</a></td>
      <td>%rdi: aio_context_t ctx_id<br>%rsi: struct iocb *iocb<br>%rdx: struct io_event *result</td>
    </tr>
    <tr>
      <td>211</td>
      <td>get_thread_area</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/get_thread_area.2.en.html">get_thread_area(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>212</td>
      <td>lookup_dcookie</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/lookup_dcookie.2.en.html">lookup_dcookie(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>213</td>
      <td>epoll_create</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/epoll_create.2.en.html">epoll_create(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbepoll_create%5Cb%2F&type=code">sys_epoll_create</a></td>
      <td>%rdi: int size</td>
    </tr>
    <tr>
      <td>214</td>
      <td>epoll_ctl_old</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/epoll_ctl_old.2.en.html">epoll_ctl_old(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>215</td>
      <td>epoll_wait_old</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/epoll_wait_old.2.en.html">epoll_wait_old(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>216</td>
      <td>remap_file_pages</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/remap_file_pages.2.en.html">remap_file_pages(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbremap_file_pages%5Cb%2F&type=code">sys_remap_file_pages</a></td>
      <td>%rdi: unsigned long start<br>%rsi: unsigned long size<br>%rdx: unsigned long prot<br>%r10: unsigned long pgoff<br>%r8: unsigned long flags</td>
    </tr>
    <tr>
      <td>217</td>
      <td>getdents64</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getdents64.2.en.html">getdents64(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetdents64%5Cb%2F&type=code">sys_getdents64</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: struct linux_dirent64 *dirent<br>%rdx: unsigned int count</td>
    </tr>
    <tr>
      <td>218</td>
      <td>set_tid_address</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/set_tid_address.2.en.html">set_tid_address(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbset_tid_address%5Cb%2F&type=code">sys_set_tid_address</a></td>
      <td>%rdi: int *tidptr</td>
    </tr>
    <tr>
      <td>219</td>
      <td>restart_syscall</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/restart_syscall.2.en.html">restart_syscall(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrestart_syscall%5Cb%2F&type=code">sys_restart_syscall</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>220</td>
      <td>semtimedop</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/semtimedop.2.en.html">semtimedop(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsemtimedop%5Cb%2F&type=code">sys_semtimedop</a></td>
      <td>%rdi: int semid<br>%rsi: struct sembuf *sops<br>%rdx: unsigned nsops<br>%r10: const struct __kernel_timespec *timeout</td>
    </tr>
    <tr>
      <td>221</td>
      <td>fadvise64</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fadvise64.2.en.html">fadvise64(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfadvise64%5Cb%2F&type=code">sys_fadvise64</a></td>
      <td>%rdi: int fd<br>%rsi: loff_t offset<br>%rdx: size_t len<br>%r10: int advice</td>
    </tr>
    <tr>
      <td>222</td>
      <td>timer_create</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/timer_create.2.en.html">timer_create(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbtimer_create%5Cb%2F&type=code">sys_timer_create</a></td>
      <td>%rdi: clockid_t which_clock<br>%rsi: struct sigevent *timer_event_spec<br>%rdx: timer_t * created_timer_id</td>
    </tr>
    <tr>
      <td>223</td>
      <td>timer_settime</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/timer_settime.2.en.html">timer_settime(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbtimer_settime%5Cb%2F&type=code">sys_timer_settime</a></td>
      <td>%rdi: timer_t timer_id<br>%rsi: int flags<br>%rdx: const struct __kernel_itimerspec *new_setting<br>%r10: struct __kernel_itimerspec *old_setting</td>
    </tr>
    <tr>
      <td>224</td>
      <td>timer_gettime</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/timer_gettime.2.en.html">timer_gettime(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbtimer_gettime%5Cb%2F&type=code">sys_timer_gettime</a></td>
      <td>%rdi: timer_t timer_id<br>%rsi: struct __kernel_itimerspec *setting</td>
    </tr>
    <tr>
      <td>225</td>
      <td>timer_getoverrun</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/timer_getoverrun.2.en.html">timer_getoverrun(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbtimer_getoverrun%5Cb%2F&type=code">sys_timer_getoverrun</a></td>
      <td>%rdi: timer_t timer_id</td>
    </tr>
    <tr>
      <td>226</td>
      <td>timer_delete</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/timer_delete.2.en.html">timer_delete(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbtimer_delete%5Cb%2F&type=code">sys_timer_delete</a></td>
      <td>%rdi: timer_t timer_id</td>
    </tr>
    <tr>
      <td>227</td>
      <td>clock_settime</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/clock_settime.2.en.html">clock_settime(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbclock_settime%5Cb%2F&type=code">sys_clock_settime</a></td>
      <td>%rdi: clockid_t which_clock<br>%rsi: const struct __kernel_timespec *tp</td>
    </tr>
    <tr>
      <td>228</td>
      <td>clock_gettime</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/clock_gettime.2.en.html">clock_gettime(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbclock_gettime%5Cb%2F&type=code">sys_clock_gettime</a></td>
      <td>%rdi: clockid_t which_clock<br>%rsi: struct __kernel_timespec *tp</td>
    </tr>
    <tr>
      <td>229</td>
      <td>clock_getres</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/clock_getres.2.en.html">clock_getres(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbclock_getres%5Cb%2F&type=code">sys_clock_getres</a></td>
      <td>%rdi: clockid_t which_clock<br>%rsi: struct __kernel_timespec *tp</td>
    </tr>
    <tr>
      <td>230</td>
      <td>clock_nanosleep</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/clock_nanosleep.2.en.html">clock_nanosleep(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbclock_nanosleep%5Cb%2F&type=code">sys_clock_nanosleep</a></td>
      <td>%rdi: clockid_t which_clock<br>%rsi: int flags<br>%rdx: const struct __kernel_timespec *rqtp<br>%r10: struct __kernel_timespec *rmtp</td>
    </tr>
    <tr>
      <td>231</td>
      <td>exit_group</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/exit_group.2.en.html">exit_group(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbexit_group%5Cb%2F&type=code">sys_exit_group</a></td>
      <td>%rdi: int error_code</td>
    </tr>
    <tr>
      <td>232</td>
      <td>epoll_wait</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/epoll_wait.2.en.html">epoll_wait(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbepoll_wait%5Cb%2F&type=code">sys_epoll_wait</a></td>
      <td>%rdi: int epfd<br>%rsi: struct epoll_event *events<br>%rdx: int maxevents<br>%r10: int timeout</td>
    </tr>
    <tr>
      <td>233</td>
      <td>epoll_ctl</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/epoll_ctl.2.en.html">epoll_ctl(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbepoll_ctl%5Cb%2F&type=code">sys_epoll_ctl</a></td>
      <td>%rdi: int epfd<br>%rsi: int op<br>%rdx: int fd<br>%r10: struct epoll_event *event</td>
    </tr>
    <tr>
      <td>234</td>
      <td>tgkill</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/tgkill.2.en.html">tgkill(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbtgkill%5Cb%2F&type=code">sys_tgkill</a></td>
      <td>%rdi: pid_t tgid<br>%rsi: pid_t pid<br>%rdx: int sig</td>
    </tr>
    <tr>
      <td>235</td>
      <td>utimes</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/utimes.2.en.html">utimes(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbutimes%5Cb%2F&type=code">sys_utimes</a></td>
      <td>%rdi: char *filename<br>%rsi: struct __kernel_old_timeval *utimes</td>
    </tr>
    <tr>
      <td>236</td>
      <td>vserver</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/vserver.2.en.html">vserver(2)</a></td>
      <td></td>
      <td>Not implemented</td>
    </tr>
    <tr>
      <td>237</td>
      <td>mbind</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mbind.2.en.html">mbind(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmbind%5Cb%2F&type=code">sys_mbind</a></td>
      <td>%rdi: unsigned long start<br>%rsi: unsigned long len<br>%rdx: unsigned long mode<br>%r10: const unsigned long *nmask<br>%r8: unsigned long maxnode<br>%r9: unsigned flags</td>
    </tr>
    <tr>
      <td>238</td>
      <td>set_mempolicy</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/set_mempolicy.2.en.html">set_mempolicy(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbset_mempolicy%5Cb%2F&type=code">sys_set_mempolicy</a></td>
      <td>%rdi: int mode<br>%rsi: const unsigned long *nmask<br>%rdx: unsigned long maxnode</td>
    </tr>
    <tr>
      <td>239</td>
      <td>get_mempolicy</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/get_mempolicy.2.en.html">get_mempolicy(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbget_mempolicy%5Cb%2F&type=code">sys_get_mempolicy</a></td>
      <td>%rdi: int *policy<br>%rsi: unsigned long *nmask<br>%rdx: unsigned long maxnode<br>%r10: unsigned long addr<br>%r8: unsigned long flags</td>
    </tr>
    <tr>
      <td>240</td>
      <td>mq_open</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mq_open.2.en.html">mq_open(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmq_open%5Cb%2F&type=code">sys_mq_open</a></td>
      <td>%rdi: const char *name<br>%rsi: int oflag<br>%rdx: umode_t mode<br>%r10: struct mq_attr *attr</td>
    </tr>
    <tr>
      <td>241</td>
      <td>mq_unlink</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mq_unlink.2.en.html">mq_unlink(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmq_unlink%5Cb%2F&type=code">sys_mq_unlink</a></td>
      <td>%rdi: const char *name</td>
    </tr>
    <tr>
      <td>242</td>
      <td>mq_timedsend</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mq_timedsend.2.en.html">mq_timedsend(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmq_timedsend%5Cb%2F&type=code">sys_mq_timedsend</a></td>
      <td>%rdi: mqd_t mqdes<br>%rsi: const char *msg_ptr<br>%rdx: size_t msg_len<br>%r10: unsigned int msg_prio<br>%r8: const struct __kernel_timespec *abs_timeout</td>
    </tr>
    <tr>
      <td>243</td>
      <td>mq_timedreceive</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mq_timedreceive.2.en.html">mq_timedreceive(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmq_timedreceive%5Cb%2F&type=code">sys_mq_timedreceive</a></td>
      <td>%rdi: mqd_t mqdes<br>%rsi: char *msg_ptr<br>%rdx: size_t msg_len<br>%r10: unsigned int *msg_prio<br>%r8: const struct __kernel_timespec *abs_timeout</td>
    </tr>
    <tr>
      <td>244</td>
      <td>mq_notify</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mq_notify.2.en.html">mq_notify(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmq_notify%5Cb%2F&type=code">sys_mq_notify</a></td>
      <td>%rdi: mqd_t mqdes<br>%rsi: const struct sigevent *notification</td>
    </tr>
    <tr>
      <td>245</td>
      <td>mq_getsetattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mq_getsetattr.2.en.html">mq_getsetattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmq_getsetattr%5Cb%2F&type=code">sys_mq_getsetattr</a></td>
      <td>%rdi: mqd_t mqdes<br>%rsi: const struct mq_attr *mqstat<br>%rdx: struct mq_attr *omqstat</td>
    </tr>
    <tr>
      <td>246</td>
      <td>kexec_load</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/kexec_load.2.en.html">kexec_load(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbkexec_load%5Cb%2F&type=code">sys_kexec_load</a></td>
      <td>%rdi: unsigned long entry<br>%rsi: unsigned long nr_segments<br>%rdx: struct kexec_segment *segments<br>%r10: unsigned long flags</td>
    </tr>
    <tr>
      <td>247</td>
      <td>waitid</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/waitid.2.en.html">waitid(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbwaitid%5Cb%2F&type=code">sys_waitid</a></td>
      <td>%rdi: int which<br>%rsi: pid_t pid<br>%rdx: struct siginfo *infop<br>%r10: int options<br>%r8: struct rusage *ru</td>
    </tr>
    <tr>
      <td>248</td>
      <td>add_key</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/add_key.2.en.html">add_key(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbadd_key%5Cb%2F&type=code">sys_add_key</a></td>
      <td>%rdi: const char *_type<br>%rsi: const char *_description<br>%rdx: const void *_payload<br>%r10: size_t plen<br>%r8: key_serial_t destringid</td>
    </tr>
    <tr>
      <td>249</td>
      <td>request_key</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/request_key.2.en.html">request_key(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrequest_key%5Cb%2F&type=code">sys_request_key</a></td>
      <td>%rdi: const char *_type<br>%rsi: const char *_description<br>%rdx: const char *_callout_info<br>%r10: key_serial_t destringid</td>
    </tr>
    <tr>
      <td>250</td>
      <td>keyctl</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/keyctl.2.en.html">keyctl(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbkeyctl%5Cb%2F&type=code">sys_keyctl</a></td>
      <td>%rdi: int cmd<br>%rsi: unsigned long arg2<br>%rdx: unsigned long arg3<br>%r10: unsigned long arg4<br>%r8: unsigned long arg5</td>
    </tr>
    <tr>
      <td>251</td>
      <td>ioprio_set</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/ioprio_set.2.en.html">ioprio_set(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbioprio_set%5Cb%2F&type=code">sys_ioprio_set</a></td>
      <td>%rdi: int which<br>%rsi: int who<br>%rdx: int ioprio</td>
    </tr>
    <tr>
      <td>252</td>
      <td>ioprio_get</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/ioprio_get.2.en.html">ioprio_get(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbioprio_get%5Cb%2F&type=code">sys_ioprio_get</a></td>
      <td>%rdi: int which<br>%rsi: int who</td>
    </tr>
    <tr>
      <td>253</td>
      <td>inotify_init</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/inotify_init.2.en.html">inotify_init(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbinotify_init%5Cb%2F&type=code">sys_inotify_init</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>254</td>
      <td>inotify_add_watch</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/inotify_add_watch.2.en.html">inotify_add_watch(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbinotify_add_watch%5Cb%2F&type=code">sys_inotify_add_watch</a></td>
      <td>%rdi: int fd<br>%rsi: const char *path<br>%rdx: u32 mask</td>
    </tr>
    <tr>
      <td>255</td>
      <td>inotify_rm_watch</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/inotify_rm_watch.2.en.html">inotify_rm_watch(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbinotify_rm_watch%5Cb%2F&type=code">sys_inotify_rm_watch</a></td>
      <td>%rdi: int fd<br>%rsi: __s32 wd</td>
    </tr>
    <tr>
      <td>256</td>
      <td>migrate_pages</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/migrate_pages.2.en.html">migrate_pages(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmigrate_pages%5Cb%2F&type=code">sys_migrate_pages</a></td>
      <td>%rdi: pid_t pid<br>%rsi: unsigned long maxnode<br>%rdx: const unsigned long *from<br>%r10: const unsigned long *to</td>
    </tr>
    <tr>
      <td>257</td>
      <td>openat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/openat.2.en.html">openat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbopenat%5Cb%2F&type=code">sys_openat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *filename<br>%rdx: int flags<br>%r10: umode_t mode</td>
    </tr>
    <tr>
      <td>258</td>
      <td>mkdirat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mkdirat.2.en.html">mkdirat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmkdirat%5Cb%2F&type=code">sys_mkdirat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char * pathname<br>%rdx: umode_t mode</td>
    </tr>
    <tr>
      <td>259</td>
      <td>mknodat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mknodat.2.en.html">mknodat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmknodat%5Cb%2F&type=code">sys_mknodat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char * filename<br>%rdx: umode_t mode<br>%r10: unsigned dev</td>
    </tr>
    <tr>
      <td>260</td>
      <td>fchownat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fchownat.2.en.html">fchownat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfchownat%5Cb%2F&type=code">sys_fchownat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *filename<br>%rdx: uid_t user<br>%r10: gid_t group<br>%r8: int flag</td>
    </tr>
    <tr>
      <td>261</td>
      <td>futimesat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/futimesat.2.en.html">futimesat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfutimesat%5Cb%2F&type=code">sys_futimesat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *filename<br>%rdx: struct __kernel_old_timeval *utimes</td>
    </tr>
    <tr>
      <td>262</td>
      <td>newfstatat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/newfstatat.2.en.html">newfstatat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbnewfstatat%5Cb%2F&type=code">sys_newfstatat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *filename<br>%rdx: struct stat *statbuf<br>%r10: int flag</td>
    </tr>
    <tr>
      <td>263</td>
      <td>unlinkat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/unlinkat.2.en.html">unlinkat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbunlinkat%5Cb%2F&type=code">sys_unlinkat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char * pathname<br>%rdx: int flag</td>
    </tr>
    <tr>
      <td>264</td>
      <td>renameat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/renameat.2.en.html">renameat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrenameat%5Cb%2F&type=code">sys_renameat</a></td>
      <td>%rdi: int olddfd<br>%rsi: const char * oldname<br>%rdx: int newdfd<br>%r10: const char * newname</td>
    </tr>
    <tr>
      <td>265</td>
      <td>linkat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/linkat.2.en.html">linkat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblinkat%5Cb%2F&type=code">sys_linkat</a></td>
      <td>%rdi: int olddfd<br>%rsi: const char *oldname<br>%rdx: int newdfd<br>%r10: const char *newname<br>%r8: int flags</td>
    </tr>
    <tr>
      <td>266</td>
      <td>symlinkat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/symlinkat.2.en.html">symlinkat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsymlinkat%5Cb%2F&type=code">sys_symlinkat</a></td>
      <td>%rdi: const char * oldname<br>%rsi: int newdfd<br>%rdx: const char * newname</td>
    </tr>
    <tr>
      <td>267</td>
      <td>readlinkat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/readlinkat.2.en.html">readlinkat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbreadlinkat%5Cb%2F&type=code">sys_readlinkat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *path<br>%rdx: char *buf<br>%r10: int bufsiz</td>
    </tr>
    <tr>
      <td>268</td>
      <td>fchmodat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fchmodat.2.en.html">fchmodat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfchmodat%5Cb%2F&type=code">sys_fchmodat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *filename<br>%rdx: umode_t mode</td>
    </tr>
    <tr>
      <td>269</td>
      <td>faccessat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/faccessat.2.en.html">faccessat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfaccessat%5Cb%2F&type=code">sys_faccessat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *filename<br>%rdx: int mode</td>
    </tr>
    <tr>
      <td>270</td>
      <td>pselect6</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pselect6.2.en.html">pselect6(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpselect6%5Cb%2F&type=code">sys_pselect6</a></td>
      <td>%rdi: int<br>%rsi: fd_set *<br>%rdx: fd_set *<br>%r10: fd_set *<br>%r8: struct __kernel_timespec *<br>%r9: void *</td>
    </tr>
    <tr>
      <td>271</td>
      <td>ppoll</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/ppoll.2.en.html">ppoll(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbppoll%5Cb%2F&type=code">sys_ppoll</a></td>
      <td>%rdi: struct pollfd *<br>%rsi: unsigned int<br>%rdx: struct __kernel_timespec *<br>%r10: const sigset_t *<br>%r8: size_t</td>
    </tr>
    <tr>
      <td>272</td>
      <td>unshare</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/unshare.2.en.html">unshare(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbunshare%5Cb%2F&type=code">sys_unshare</a></td>
      <td>%rdi: unsigned long unshare_flags</td>
    </tr>
    <tr>
      <td>273</td>
      <td>set_robust_list</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/set_robust_list.2.en.html">set_robust_list(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbset_robust_list%5Cb%2F&type=code">sys_set_robust_list</a></td>
      <td>%rdi: struct robust_list_head *head<br>%rsi: size_t len</td>
    </tr>
    <tr>
      <td>274</td>
      <td>get_robust_list</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/get_robust_list.2.en.html">get_robust_list(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbget_robust_list%5Cb%2F&type=code">sys_get_robust_list</a></td>
      <td>%rdi: int pid<br>%rsi: struct robust_list_head * *head_ptr<br>%rdx: size_t *len_ptr</td>
    </tr>
    <tr>
      <td>275</td>
      <td>splice</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/splice.2.en.html">splice(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsplice%5Cb%2F&type=code">sys_splice</a></td>
      <td>%rdi: int fd_in<br>%rsi: loff_t *off_in<br>%rdx: int fd_out<br>%r10: loff_t *off_out<br>%r8: size_t len<br>%r9: unsigned int flags</td>
    </tr>
    <tr>
      <td>276</td>
      <td>tee</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/tee.2.en.html">tee(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbtee%5Cb%2F&type=code">sys_tee</a></td>
      <td>%rdi: int fdin<br>%rsi: int fdout<br>%rdx: size_t len<br>%r10: unsigned int flags</td>
    </tr>
    <tr>
      <td>277</td>
      <td>sync_file_range</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sync_file_range.2.en.html">sync_file_range(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsync_file_range%5Cb%2F&type=code">sys_sync_file_range</a></td>
      <td>%rdi: int fd<br>%rsi: loff_t offset<br>%rdx: loff_t nbytes<br>%r10: unsigned int flags</td>
    </tr>
    <tr>
      <td>278</td>
      <td>vmsplice</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/vmsplice.2.en.html">vmsplice(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbvmsplice%5Cb%2F&type=code">sys_vmsplice</a></td>
      <td>%rdi: int fd<br>%rsi: const struct iovec *iov<br>%rdx: unsigned long nr_segs<br>%r10: unsigned int flags</td>
    </tr>
    <tr>
      <td>279</td>
      <td>move_pages</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/move_pages.2.en.html">move_pages(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmove_pages%5Cb%2F&type=code">sys_move_pages</a></td>
      <td>%rdi: pid_t pid<br>%rsi: unsigned long nr_pages<br>%rdx: const void * *pages<br>%r10: const int *nodes<br>%r8: int *status<br>%r9: int flags</td>
    </tr>
    <tr>
      <td>280</td>
      <td>utimensat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/utimensat.2.en.html">utimensat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbutimensat%5Cb%2F&type=code">sys_utimensat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *filename<br>%rdx: struct __kernel_timespec *utimes<br>%r10: int flags</td>
    </tr>
    <tr>
      <td>281</td>
      <td>epoll_pwait</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/epoll_pwait.2.en.html">epoll_pwait(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbepoll_pwait%5Cb%2F&type=code">sys_epoll_pwait</a></td>
      <td>%rdi: int epfd<br>%rsi: struct epoll_event *events<br>%rdx: int maxevents<br>%r10: int timeout<br>%r8: const sigset_t *sigmask<br>%r9: size_t sigsetsize</td>
    </tr>
    <tr>
      <td>282</td>
      <td>signalfd</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/signalfd.2.en.html">signalfd(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsignalfd%5Cb%2F&type=code">sys_signalfd</a></td>
      <td>%rdi: int ufd<br>%rsi: sigset_t *user_mask<br>%rdx: size_t sizemask</td>
    </tr>
    <tr>
      <td>283</td>
      <td>timerfd_create</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/timerfd_create.2.en.html">timerfd_create(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbtimerfd_create%5Cb%2F&type=code">sys_timerfd_create</a></td>
      <td>%rdi: int clockid<br>%rsi: int flags</td>
    </tr>
    <tr>
      <td>284</td>
      <td>eventfd</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/eventfd.2.en.html">eventfd(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbeventfd%5Cb%2F&type=code">sys_eventfd</a></td>
      <td>%rdi: unsigned int count</td>
    </tr>
    <tr>
      <td>285</td>
      <td>fallocate</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fallocate.2.en.html">fallocate(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfallocate%5Cb%2F&type=code">sys_fallocate</a></td>
      <td>%rdi: int fd<br>%rsi: int mode<br>%rdx: loff_t offset<br>%r10: loff_t len</td>
    </tr>
    <tr>
      <td>286</td>
      <td>timerfd_settime</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/timerfd_settime.2.en.html">timerfd_settime(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbtimerfd_settime%5Cb%2F&type=code">sys_timerfd_settime</a></td>
      <td>%rdi: int ufd<br>%rsi: int flags<br>%rdx: const struct __kernel_itimerspec *utmr<br>%r10: struct __kernel_itimerspec *otmr</td>
    </tr>
    <tr>
      <td>287</td>
      <td>timerfd_gettime</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/timerfd_gettime.2.en.html">timerfd_gettime(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbtimerfd_gettime%5Cb%2F&type=code">sys_timerfd_gettime</a></td>
      <td>%rdi: int ufd<br>%rsi: struct __kernel_itimerspec *otmr</td>
    </tr>
    <tr>
      <td>288</td>
      <td>accept4</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/accept4.2.en.html">accept4(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbaccept4%5Cb%2F&type=code">sys_accept4</a></td>
      <td>%rdi: int<br>%rsi: struct sockaddr *<br>%rdx: int *<br>%r10: int</td>
    </tr>
    <tr>
      <td>289</td>
      <td>signalfd4</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/signalfd4.2.en.html">signalfd4(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsignalfd4%5Cb%2F&type=code">sys_signalfd4</a></td>
      <td>%rdi: int ufd<br>%rsi: sigset_t *user_mask<br>%rdx: size_t sizemask<br>%r10: int flags</td>
    </tr>
    <tr>
      <td>290</td>
      <td>eventfd2</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/eventfd2.2.en.html">eventfd2(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbeventfd2%5Cb%2F&type=code">sys_eventfd2</a></td>
      <td>%rdi: unsigned int count<br>%rsi: int flags</td>
    </tr>
    <tr>
      <td>291</td>
      <td>epoll_create1</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/epoll_create1.2.en.html">epoll_create1(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbepoll_create1%5Cb%2F&type=code">sys_epoll_create1</a></td>
      <td>%rdi: int flags</td>
    </tr>
    <tr>
      <td>292</td>
      <td>dup3</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/dup3.2.en.html">dup3(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbdup3%5Cb%2F&type=code">sys_dup3</a></td>
      <td>%rdi: unsigned int oldfd<br>%rsi: unsigned int newfd<br>%rdx: int flags</td>
    </tr>
    <tr>
      <td>293</td>
      <td>pipe2</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pipe2.2.en.html">pipe2(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpipe2%5Cb%2F&type=code">sys_pipe2</a></td>
      <td>%rdi: int *fildes<br>%rsi: int flags</td>
    </tr>
    <tr>
      <td>294</td>
      <td>inotify_init1</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/inotify_init1.2.en.html">inotify_init1(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbinotify_init1%5Cb%2F&type=code">sys_inotify_init1</a></td>
      <td>%rdi: int flags</td>
    </tr>
    <tr>
      <td>295</td>
      <td>preadv</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/preadv.2.en.html">preadv(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpreadv%5Cb%2F&type=code">sys_preadv</a></td>
      <td>%rdi: unsigned long fd<br>%rsi: const struct iovec *vec<br>%rdx: unsigned long vlen<br>%r10: unsigned long pos_l<br>%r8: unsigned long pos_h</td>
    </tr>
    <tr>
      <td>296</td>
      <td>pwritev</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pwritev.2.en.html">pwritev(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpwritev%5Cb%2F&type=code">sys_pwritev</a></td>
      <td>%rdi: unsigned long fd<br>%rsi: const struct iovec *vec<br>%rdx: unsigned long vlen<br>%r10: unsigned long pos_l<br>%r8: unsigned long pos_h</td>
    </tr>
    <tr>
      <td>297</td>
      <td>rt_tgsigqueueinfo</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/rt_tgsigqueueinfo.2.en.html">rt_tgsigqueueinfo(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrt_tgsigqueueinfo%5Cb%2F&type=code">sys_rt_tgsigqueueinfo</a></td>
      <td>%rdi: pid_t tgid<br>%rsi: pid_t pid<br>%rdx: int sig<br>%r10: siginfo_t *uinfo</td>
    </tr>
    <tr>
      <td>298</td>
      <td>perf_event_open</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/perf_event_open.2.en.html">perf_event_open(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbperf_event_open%5Cb%2F&type=code">sys_perf_event_open</a></td>
      <td>%rdi: struct perf_event_attr *attr_uptr<br>%rsi: pid_t pid<br>%rdx: int cpu<br>%r10: int group_fd<br>%r8: unsigned long flags</td>
    </tr>
    <tr>
      <td>299</td>
      <td>recvmmsg</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/recvmmsg.2.en.html">recvmmsg(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrecvmmsg%5Cb%2F&type=code">sys_recvmmsg</a></td>
      <td>%rdi: int fd<br>%rsi: struct mmsghdr *msg<br>%rdx: unsigned int vlen<br>%r10: unsigned flags<br>%r8: struct __kernel_timespec *timeout</td>
    </tr>
    <tr>
      <td>300</td>
      <td>fanotify_init</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fanotify_init.2.en.html">fanotify_init(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfanotify_init%5Cb%2F&type=code">sys_fanotify_init</a></td>
      <td>%rdi: unsigned int flags<br>%rsi: unsigned int event_f_flags</td>
    </tr>
    <tr>
      <td>301</td>
      <td>fanotify_mark</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fanotify_mark.2.en.html">fanotify_mark(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfanotify_mark%5Cb%2F&type=code">sys_fanotify_mark</a></td>
      <td>%rdi: int fanotify_fd<br>%rsi: unsigned int flags<br>%rdx: unsigned int mask_1<br>%r10: unsigned int mask_2<br>%r8: int dfd<br>%r9: const char * pathname</td>
    </tr>
    <tr>
      <td>302</td>
      <td>prlimit64</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/prlimit64.2.en.html">prlimit64(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbprlimit64%5Cb%2F&type=code">sys_prlimit64</a></td>
      <td>%rdi: pid_t pid<br>%rsi: unsigned int resource<br>%rdx: const struct rlimit64 *new_rlim<br>%r10: struct rlimit64 *old_rlim</td>
    </tr>
    <tr>
      <td>303</td>
      <td>name_to_handle_at</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/name_to_handle_at.2.en.html">name_to_handle_at(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbname_to_handle_at%5Cb%2F&type=code">sys_name_to_handle_at</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *name<br>%rdx: struct file_handle *handle<br>%r10: void *mnt_id<br>%r8: int flag</td>
    </tr>
    <tr>
      <td>304</td>
      <td>open_by_handle_at</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/open_by_handle_at.2.en.html">open_by_handle_at(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbopen_by_handle_at%5Cb%2F&type=code">sys_open_by_handle_at</a></td>
      <td>%rdi: int mountdirfd<br>%rsi: struct file_handle *handle<br>%rdx: int flags</td>
    </tr>
    <tr>
      <td>305</td>
      <td>clock_adjtime</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/clock_adjtime.2.en.html">clock_adjtime(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbclock_adjtime%5Cb%2F&type=code">sys_clock_adjtime</a></td>
      <td>%rdi: clockid_t which_clock<br>%rsi: struct __kernel_timex *tx</td>
    </tr>
    <tr>
      <td>306</td>
      <td>syncfs</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/syncfs.2.en.html">syncfs(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsyncfs%5Cb%2F&type=code">sys_syncfs</a></td>
      <td>%rdi: int fd</td>
    </tr>
    <tr>
      <td>307</td>
      <td>sendmmsg</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sendmmsg.2.en.html">sendmmsg(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsendmmsg%5Cb%2F&type=code">sys_sendmmsg</a></td>
      <td>%rdi: int fd<br>%rsi: struct mmsghdr *msg<br>%rdx: unsigned int vlen<br>%r10: unsigned flags</td>
    </tr>
    <tr>
      <td>308</td>
      <td>setns</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setns.2.en.html">setns(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetns%5Cb%2F&type=code">sys_setns</a></td>
      <td>%rdi: int fd<br>%rsi: int nstype</td>
    </tr>
    <tr>
      <td>309</td>
      <td>getcpu</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getcpu.2.en.html">getcpu(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetcpu%5Cb%2F&type=code">sys_getcpu</a></td>
      <td>%rdi: unsigned *cpu<br>%rsi: unsigned *node<br>%rdx: struct getcpu_cache *cache</td>
    </tr>
    <tr>
      <td>310</td>
      <td>process_vm_readv</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/process_vm_readv.2.en.html">process_vm_readv(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbprocess_vm_readv%5Cb%2F&type=code">sys_process_vm_readv</a></td>
      <td>%rdi: pid_t pid<br>%rsi: const struct iovec *lvec<br>%rdx: unsigned long liovcnt<br>%r10: const struct iovec *rvec<br>%r8: unsigned long riovcnt<br>%r9: unsigned long flags</td>
    </tr>
    <tr>
      <td>311</td>
      <td>process_vm_writev</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/process_vm_writev.2.en.html">process_vm_writev(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbprocess_vm_writev%5Cb%2F&type=code">sys_process_vm_writev</a></td>
      <td>%rdi: pid_t pid<br>%rsi: const struct iovec *lvec<br>%rdx: unsigned long liovcnt<br>%r10: const struct iovec *rvec<br>%r8: unsigned long riovcnt<br>%r9: unsigned long flags</td>
    </tr>
    <tr>
      <td>312</td>
      <td>kcmp</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/kcmp.2.en.html">kcmp(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbkcmp%5Cb%2F&type=code">sys_kcmp</a></td>
      <td>%rdi: pid_t pid1<br>%rsi: pid_t pid2<br>%rdx: int type<br>%r10: unsigned long idx1<br>%r8: unsigned long idx2</td>
    </tr>
    <tr>
      <td>313</td>
      <td>finit_module</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/finit_module.2.en.html">finit_module(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfinit_module%5Cb%2F&type=code">sys_finit_module</a></td>
      <td>%rdi: int fd<br>%rsi: const char *uargs<br>%rdx: int flags</td>
    </tr>
    <tr>
      <td>314</td>
      <td>sched_setattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sched_setattr.2.en.html">sched_setattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsched_setattr%5Cb%2F&type=code">sys_sched_setattr</a></td>
      <td>%rdi: pid_t pid<br>%rsi: struct sched_attr *attr<br>%rdx: unsigned int flags</td>
    </tr>
    <tr>
      <td>315</td>
      <td>sched_getattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/sched_getattr.2.en.html">sched_getattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsched_getattr%5Cb%2F&type=code">sys_sched_getattr</a></td>
      <td>%rdi: pid_t pid<br>%rsi: struct sched_attr *attr<br>%rdx: unsigned int size<br>%r10: unsigned int flags</td>
    </tr>
    <tr>
      <td>316</td>
      <td>renameat2</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/renameat2.2.en.html">renameat2(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrenameat2%5Cb%2F&type=code">sys_renameat2</a></td>
      <td>%rdi: int olddfd<br>%rsi: const char *oldname<br>%rdx: int newdfd<br>%r10: const char *newname<br>%r8: unsigned int flags</td>
    </tr>
    <tr>
      <td>317</td>
      <td>seccomp</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/seccomp.2.en.html">seccomp(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbseccomp%5Cb%2F&type=code">sys_seccomp</a></td>
      <td>%rdi: unsigned int op<br>%rsi: unsigned int flags<br>%rdx: void *uargs</td>
    </tr>
    <tr>
      <td>318</td>
      <td>getrandom</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getrandom.2.en.html">getrandom(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetrandom%5Cb%2F&type=code">sys_getrandom</a></td>
      <td>%rdi: char *buf<br>%rsi: size_t count<br>%rdx: unsigned int flags</td>
    </tr>
    <tr>
      <td>319</td>
      <td>memfd_create</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/memfd_create.2.en.html">memfd_create(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmemfd_create%5Cb%2F&type=code">sys_memfd_create</a></td>
      <td>%rdi: const char *uname_ptr<br>%rsi: unsigned int flags</td>
    </tr>
    <tr>
      <td>320</td>
      <td>kexec_file_load</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/kexec_file_load.2.en.html">kexec_file_load(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbkexec_file_load%5Cb%2F&type=code">sys_kexec_file_load</a></td>
      <td>%rdi: int kernel_fd<br>%rsi: int initrd_fd<br>%rdx: unsigned long cmdline_len<br>%r10: const char *cmdline_ptr<br>%r8: unsigned long flags</td>
    </tr>
    <tr>
      <td>321</td>
      <td>bpf</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/bpf.2.en.html">bpf(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbbpf%5Cb%2F&type=code">sys_bpf</a></td>
      <td>%rdi: int cmd<br>%rsi: union bpf_attr *attr<br>%rdx: unsigned int size</td>
    </tr>
    <tr>
      <td>322</td>
      <td>execveat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/execveat.2.en.html">execveat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbexecveat%5Cb%2F&type=code">sys_execveat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *filename<br>%rdx: const char *const *argv<br>%r10: const char *const *envp<br>%r8: int flags</td>
    </tr>
    <tr>
      <td>323</td>
      <td>userfaultfd</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/userfaultfd.2.en.html">userfaultfd(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbuserfaultfd%5Cb%2F&type=code">sys_userfaultfd</a></td>
      <td>%rdi: int flags</td>
    </tr>
    <tr>
      <td>324</td>
      <td>membarrier</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/membarrier.2.en.html">membarrier(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmembarrier%5Cb%2F&type=code">sys_membarrier</a></td>
      <td>%rdi: int cmd<br>%rsi: unsigned int flags<br>%rdx: int cpu_id</td>
    </tr>
    <tr>
      <td>325</td>
      <td>mlock2</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mlock2.2.en.html">mlock2(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmlock2%5Cb%2F&type=code">sys_mlock2</a></td>
      <td>%rdi: unsigned long start<br>%rsi: size_t len<br>%rdx: int flags</td>
    </tr>
    <tr>
      <td>326</td>
      <td>copy_file_range</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/copy_file_range.2.en.html">copy_file_range(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbcopy_file_range%5Cb%2F&type=code">sys_copy_file_range</a></td>
      <td>%rdi: int fd_in<br>%rsi: loff_t *off_in<br>%rdx: int fd_out<br>%r10: loff_t *off_out<br>%r8: size_t len<br>%r9: unsigned int flags</td>
    </tr>
    <tr>
      <td>327</td>
      <td>preadv2</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/preadv2.2.en.html">preadv2(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpreadv2%5Cb%2F&type=code">sys_preadv2</a></td>
      <td>%rdi: unsigned long fd<br>%rsi: const struct iovec *vec<br>%rdx: unsigned long vlen<br>%r10: unsigned long pos_l<br>%r8: unsigned long pos_h<br>%r9: rwf_t flags</td>
    </tr>
    <tr>
      <td>328</td>
      <td>pwritev2</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pwritev2.2.en.html">pwritev2(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpwritev2%5Cb%2F&type=code">sys_pwritev2</a></td>
      <td>%rdi: unsigned long fd<br>%rsi: const struct iovec *vec<br>%rdx: unsigned long vlen<br>%r10: unsigned long pos_l<br>%r8: unsigned long pos_h<br>%r9: rwf_t flags</td>
    </tr>
    <tr>
      <td>329</td>
      <td>pkey_mprotect</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pkey_mprotect.2.en.html">pkey_mprotect(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpkey_mprotect%5Cb%2F&type=code">sys_pkey_mprotect</a></td>
      <td>%rdi: unsigned long start<br>%rsi: size_t len<br>%rdx: unsigned long prot<br>%r10: int pkey</td>
    </tr>
    <tr>
      <td>330</td>
      <td>pkey_alloc</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pkey_alloc.2.en.html">pkey_alloc(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpkey_alloc%5Cb%2F&type=code">sys_pkey_alloc</a></td>
      <td>%rdi: unsigned long flags<br>%rsi: unsigned long init_val</td>
    </tr>
    <tr>
      <td>331</td>
      <td>pkey_free</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pkey_free.2.en.html">pkey_free(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpkey_free%5Cb%2F&type=code">sys_pkey_free</a></td>
      <td>%rdi: int pkey</td>
    </tr>
    <tr>
      <td>332</td>
      <td>statx</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/statx.2.en.html">statx(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbstatx%5Cb%2F&type=code">sys_statx</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *path<br>%rdx: unsigned flags<br>%r10: unsigned mask<br>%r8: struct statx *buffer</td>
    </tr>
    <tr>
      <td>333</td>
      <td>io_pgetevents</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/io_pgetevents.2.en.html">io_pgetevents(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbio_pgetevents%5Cb%2F&type=code">sys_io_pgetevents</a></td>
      <td>%rdi: aio_context_t ctx_id<br>%rsi: long min_nr<br>%rdx: long nr<br>%r10: struct io_event *events<br>%r8: struct __kernel_timespec *timeout<br>%r9: const struct __aio_sigset *sig</td>
    </tr>
    <tr>
      <td>334</td>
      <td>rseq</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/rseq.2.en.html">rseq(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbrseq%5Cb%2F&type=code">sys_rseq</a></td>
      <td>%rdi: struct rseq *rseq<br>%rsi: uint32_t rseq_len<br>%rdx: int flags<br>%r10: uint32_t sig</td>
    </tr>
    <tr>
      <td>335</td>
      <td>uretprobe</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/uretprobe.2.en.html">uretprobe(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cburetprobe%5Cb%2F&type=code">sys_uretprobe</a></td>
      <td>No arguments</td>
    </tr>
    <tr>
      <td>424</td>
      <td>pidfd_send_signal</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pidfd_send_signal.2.en.html">pidfd_send_signal(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpidfd_send_signal%5Cb%2F&type=code">sys_pidfd_send_signal</a></td>
      <td>%rdi: int pidfd<br>%rsi: int sig<br>%rdx: siginfo_t *info<br>%r10: unsigned int flags</td>
    </tr>
    <tr>
      <td>425</td>
      <td>io_uring_setup</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/io_uring_setup.2.en.html">io_uring_setup(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbio_uring_setup%5Cb%2F&type=code">sys_io_uring_setup</a></td>
      <td>%rdi: u32 entries<br>%rsi: struct io_uring_params *p</td>
    </tr>
    <tr>
      <td>426</td>
      <td>io_uring_enter</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/io_uring_enter.2.en.html">io_uring_enter(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbio_uring_enter%5Cb%2F&type=code">sys_io_uring_enter</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: u32 to_submit<br>%rdx: u32 min_complete<br>%r10: u32 flags<br>%r8: const void *argp<br>%r9: size_t argsz</td>
    </tr>
    <tr>
      <td>427</td>
      <td>io_uring_register</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/io_uring_register.2.en.html">io_uring_register(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbio_uring_register%5Cb%2F&type=code">sys_io_uring_register</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: unsigned int op<br>%rdx: void *arg<br>%r10: unsigned int nr_args</td>
    </tr>
    <tr>
      <td>428</td>
      <td>open_tree</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/open_tree.2.en.html">open_tree(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbopen_tree%5Cb%2F&type=code">sys_open_tree</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *path<br>%rdx: unsigned flags</td>
    </tr>
    <tr>
      <td>429</td>
      <td>move_mount</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/move_mount.2.en.html">move_mount(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmove_mount%5Cb%2F&type=code">sys_move_mount</a></td>
      <td>%rdi: int from_dfd<br>%rsi: const char *from_path<br>%rdx: int to_dfd<br>%r10: const char *to_path<br>%r8: unsigned int ms_flags</td>
    </tr>
    <tr>
      <td>430</td>
      <td>fsopen</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fsopen.2.en.html">fsopen(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfsopen%5Cb%2F&type=code">sys_fsopen</a></td>
      <td>%rdi: const char *fs_name<br>%rsi: unsigned int flags</td>
    </tr>
    <tr>
      <td>431</td>
      <td>fsconfig</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fsconfig.2.en.html">fsconfig(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfsconfig%5Cb%2F&type=code">sys_fsconfig</a></td>
      <td>%rdi: int fs_fd<br>%rsi: unsigned int cmd<br>%rdx: const char *key<br>%r10: const void *value<br>%r8: int aux</td>
    </tr>
    <tr>
      <td>432</td>
      <td>fsmount</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fsmount.2.en.html">fsmount(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfsmount%5Cb%2F&type=code">sys_fsmount</a></td>
      <td>%rdi: int fs_fd<br>%rsi: unsigned int flags<br>%rdx: unsigned int ms_flags</td>
    </tr>
    <tr>
      <td>433</td>
      <td>fspick</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fspick.2.en.html">fspick(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfspick%5Cb%2F&type=code">sys_fspick</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *path<br>%rdx: unsigned int flags</td>
    </tr>
    <tr>
      <td>434</td>
      <td>pidfd_open</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pidfd_open.2.en.html">pidfd_open(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpidfd_open%5Cb%2F&type=code">sys_pidfd_open</a></td>
      <td>%rdi: pid_t pid<br>%rsi: unsigned int flags</td>
    </tr>
    <tr>
      <td>435</td>
      <td>clone3</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/clone3.2.en.html">clone3(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbclone3%5Cb%2F&type=code">sys_clone3</a></td>
      <td>%rdi: struct clone_args *uargs<br>%rsi: size_t size</td>
    </tr>
    <tr>
      <td>436</td>
      <td>close_range</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/close_range.2.en.html">close_range(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbclose_range%5Cb%2F&type=code">sys_close_range</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: unsigned int max_fd<br>%rdx: unsigned int flags</td>
    </tr>
    <tr>
      <td>437</td>
      <td>openat2</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/openat2.2.en.html">openat2(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbopenat2%5Cb%2F&type=code">sys_openat2</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *filename<br>%rdx: struct open_how *how<br>%r10: size_t size</td>
    </tr>
    <tr>
      <td>438</td>
      <td>pidfd_getfd</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/pidfd_getfd.2.en.html">pidfd_getfd(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbpidfd_getfd%5Cb%2F&type=code">sys_pidfd_getfd</a></td>
      <td>%rdi: int pidfd<br>%rsi: int fd<br>%rdx: unsigned int flags</td>
    </tr>
    <tr>
      <td>439</td>
      <td>faccessat2</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/faccessat2.2.en.html">faccessat2(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfaccessat2%5Cb%2F&type=code">sys_faccessat2</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *filename<br>%rdx: int mode<br>%r10: int flags</td>
    </tr>
    <tr>
      <td>440</td>
      <td>process_madvise</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/process_madvise.2.en.html">process_madvise(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbprocess_madvise%5Cb%2F&type=code">sys_process_madvise</a></td>
      <td>%rdi: int pidfd<br>%rsi: const struct iovec *vec<br>%rdx: size_t vlen<br>%r10: int behavior<br>%r8: unsigned int flags</td>
    </tr>
    <tr>
      <td>441</td>
      <td>epoll_pwait2</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/epoll_pwait2.2.en.html">epoll_pwait2(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbepoll_pwait2%5Cb%2F&type=code">sys_epoll_pwait2</a></td>
      <td>%rdi: int epfd<br>%rsi: struct epoll_event *events<br>%rdx: int maxevents<br>%r10: const struct __kernel_timespec *timeout<br>%r8: const sigset_t *sigmask<br>%r9: size_t sigsetsize</td>
    </tr>
    <tr>
      <td>442</td>
      <td>mount_setattr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mount_setattr.2.en.html">mount_setattr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmount_setattr%5Cb%2F&type=code">sys_mount_setattr</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *path<br>%rdx: unsigned int flags<br>%r10: struct mount_attr *uattr<br>%r8: size_t usize</td>
    </tr>
    <tr>
      <td>443</td>
      <td>quotactl_fd</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/quotactl_fd.2.en.html">quotactl_fd(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbquotactl_fd%5Cb%2F&type=code">sys_quotactl_fd</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: unsigned int cmd<br>%rdx: qid_t id<br>%r10: void *addr</td>
    </tr>
    <tr>
      <td>444</td>
      <td>landlock_create_ruleset</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/landlock_create_ruleset.2.en.html">landlock_create_ruleset(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblandlock_create_ruleset%5Cb%2F&type=code">sys_landlock_create_ruleset</a></td>
      <td>%rdi: const struct landlock_ruleset_attr *attr<br>%rsi: size_t size<br>%rdx: __u32 flags</td>
    </tr>
    <tr>
      <td>445</td>
      <td>landlock_add_rule</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/landlock_add_rule.2.en.html">landlock_add_rule(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblandlock_add_rule%5Cb%2F&type=code">sys_landlock_add_rule</a></td>
      <td>%rdi: int ruleset_fd<br>%rsi: enum landlock_rule_type rule_type<br>%rdx: const void *rule_attr<br>%r10: __u32 flags</td>
    </tr>
    <tr>
      <td>446</td>
      <td>landlock_restrict_self</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/landlock_restrict_self.2.en.html">landlock_restrict_self(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblandlock_restrict_self%5Cb%2F&type=code">sys_landlock_restrict_self</a></td>
      <td>%rdi: int ruleset_fd<br>%rsi: __u32 flags</td>
    </tr>
    <tr>
      <td>447</td>
      <td>memfd_secret</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/memfd_secret.2.en.html">memfd_secret(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmemfd_secret%5Cb%2F&type=code">sys_memfd_secret</a></td>
      <td>%rdi: unsigned int flags</td>
    </tr>
    <tr>
      <td>448</td>
      <td>process_mrelease</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/process_mrelease.2.en.html">process_mrelease(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbprocess_mrelease%5Cb%2F&type=code">sys_process_mrelease</a></td>
      <td>%rdi: int pidfd<br>%rsi: unsigned int flags</td>
    </tr>
    <tr>
      <td>449</td>
      <td>futex_waitv</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/futex_waitv.2.en.html">futex_waitv(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfutex_waitv%5Cb%2F&type=code">sys_futex_waitv</a></td>
      <td>%rdi: struct futex_waitv *waiters<br>%rsi: unsigned int nr_futexes<br>%rdx: unsigned int flags<br>%r10: struct __kernel_timespec *timeout<br>%r8: clockid_t clockid</td>
    </tr>
    <tr>
      <td>450</td>
      <td>set_mempolicy_home_node</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/set_mempolicy_home_node.2.en.html">set_mempolicy_home_node(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbset_mempolicy_home_node%5Cb%2F&type=code">sys_set_mempolicy_home_node</a></td>
      <td>%rdi: unsigned long start<br>%rsi: unsigned long len<br>%rdx: unsigned long home_node<br>%r10: unsigned long flags</td>
    </tr>
    <tr>
      <td>451</td>
      <td>cachestat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/cachestat.2.en.html">cachestat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbcachestat%5Cb%2F&type=code">sys_cachestat</a></td>
      <td>%rdi: unsigned int fd<br>%rsi: struct cachestat_range *cstat_range<br>%rdx: struct cachestat *cstat<br>%r10: unsigned int flags</td>
    </tr>
    <tr>
      <td>452</td>
      <td>fchmodat2</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/fchmodat2.2.en.html">fchmodat2(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfchmodat2%5Cb%2F&type=code">sys_fchmodat2</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *filename<br>%rdx: umode_t mode<br>%r10: unsigned int flags</td>
    </tr>
    <tr>
      <td>453</td>
      <td>map_shadow_stack</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/map_shadow_stack.2.en.html">map_shadow_stack(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmap_shadow_stack%5Cb%2F&type=code">sys_map_shadow_stack</a></td>
      <td>%rdi: unsigned long addr<br>%rsi: unsigned long size<br>%rdx: unsigned int flags</td>
    </tr>
    <tr>
      <td>454</td>
      <td>futex_wake</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/futex_wake.2.en.html">futex_wake(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfutex_wake%5Cb%2F&type=code">sys_futex_wake</a></td>
      <td>%rdi: void *uaddr<br>%rsi: unsigned long mask<br>%rdx: int nr<br>%r10: unsigned int flags</td>
    </tr>
    <tr>
      <td>455</td>
      <td>futex_wait</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/futex_wait.2.en.html">futex_wait(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfutex_wait%5Cb%2F&type=code">sys_futex_wait</a></td>
      <td>%rdi: void *uaddr<br>%rsi: unsigned long val<br>%rdx: unsigned long mask<br>%r10: unsigned int flags<br>%r8: struct __kernel_timespec *timespec<br>%r9: clockid_t clockid</td>
    </tr>
    <tr>
      <td>456</td>
      <td>futex_requeue</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/futex_requeue.2.en.html">futex_requeue(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbfutex_requeue%5Cb%2F&type=code">sys_futex_requeue</a></td>
      <td>%rdi: struct futex_waitv *waiters<br>%rsi: unsigned int flags<br>%rdx: int nr_wake<br>%r10: int nr_requeue</td>
    </tr>
    <tr>
      <td>457</td>
      <td>statmount</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/statmount.2.en.html">statmount(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbstatmount%5Cb%2F&type=code">sys_statmount</a></td>
      <td>%rdi: const struct mnt_id_req *req<br>%rsi: struct statmount *buf<br>%rdx: size_t bufsize<br>%r10: unsigned int flags</td>
    </tr>
    <tr>
      <td>458</td>
      <td>listmount</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/listmount.2.en.html">listmount(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblistmount%5Cb%2F&type=code">sys_listmount</a></td>
      <td>%rdi: const struct mnt_id_req *req<br>%rsi: u64 *mnt_ids<br>%rdx: size_t nr_mnt_ids<br>%r10: unsigned int flags</td>
    </tr>
    <tr>
      <td>459</td>
      <td>lsm_get_self_attr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/lsm_get_self_attr.2.en.html">lsm_get_self_attr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblsm_get_self_attr%5Cb%2F&type=code">sys_lsm_get_self_attr</a></td>
      <td>%rdi: unsigned int attr<br>%rsi: struct lsm_ctx *ctx<br>%rdx: u32 *size<br>%r10: u32 flags</td>
    </tr>
    <tr>
      <td>460</td>
      <td>lsm_set_self_attr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/lsm_set_self_attr.2.en.html">lsm_set_self_attr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblsm_set_self_attr%5Cb%2F&type=code">sys_lsm_set_self_attr</a></td>
      <td>%rdi: unsigned int attr<br>%rsi: struct lsm_ctx *ctx<br>%rdx: u32 size<br>%r10: u32 flags</td>
    </tr>
    <tr>
      <td>461</td>
      <td>lsm_list_modules</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/lsm_list_modules.2.en.html">lsm_list_modules(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblsm_list_modules%5Cb%2F&type=code">sys_lsm_list_modules</a></td>
      <td>%rdi: u64 *ids<br>%rsi: u32 *size<br>%rdx: u32 flags</td>
    </tr>
    <tr>
      <td>462</td>
      <td>mseal</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/mseal.2.en.html">mseal(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbmseal%5Cb%2F&type=code">sys_mseal</a></td>
      <td>%rdi: unsigned long start<br>%rsi: size_t len<br>%rdx: unsigned long flags</td>
    </tr>
    <tr>
      <td>463</td>
      <td>setxattrat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/setxattrat.2.en.html">setxattrat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbsetxattrat%5Cb%2F&type=code">sys_setxattrat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *path<br>%rdx: unsigned int at_flags<br>%r10: const char *name<br>%r8: const struct xattr_args *args<br>%r9: size_t size</td>
    </tr>
    <tr>
      <td>464</td>
      <td>getxattrat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/getxattrat.2.en.html">getxattrat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbgetxattrat%5Cb%2F&type=code">sys_getxattrat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *path<br>%rdx: unsigned int at_flags<br>%r10: const char *name<br>%r8: struct xattr_args *args<br>%r9: size_t size</td>
    </tr>
    <tr>
      <td>465</td>
      <td>listxattrat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/listxattrat.2.en.html">listxattrat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cblistxattrat%5Cb%2F&type=code">sys_listxattrat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *path<br>%rdx: unsigned int at_flags<br>%r10: char *list<br>%r8: size_t size</td>
    </tr>
    <tr>
      <td>466</td>
      <td>removexattrat</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/removexattrat.2.en.html">removexattrat(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbremovexattrat%5Cb%2F&type=code">sys_removexattrat</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *path<br>%rdx: unsigned int at_flags<br>%r10: const char *name</td>
    </tr>
    <tr>
      <td>467</td>
      <td>open_tree_attr</td>
      <td><a href="https://manpages.debian.org/unstable/manpages-dev/open_tree_attr.2.en.html">open_tree_attr(2)</a></td>
      <td><a href="https://github.com/search?q=repo%3Atorvalds%2Flinux+%2FSYSCALL_DEFINE%5B%5E%2C%5D*%5Cbopen_tree_attr%5Cb%2F&type=code">sys_open_tree_attr</a></td>
      <td>%rdi: int dfd<br>%rsi: const char *path<br>%rdx: unsigned flags<br>%r10: struct mount_attr *uattr<br>%r8: size_t usize</td>
    </tr>
  </tbody>
</table>

---

Abstracted from: https://filippo.io/linux-syscall-table/ 
Credit: @FiloSottile
