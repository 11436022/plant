雖然現在已經有 yum/dnf 等工具，但是身為一位稱職的系統管理員來仍然需要瞭解 RPM 的基本管理方式，以便在除錯、離線管理或查詢時有更精準的操作。

以下簡單示範使用 rpm 管理方法：

* 安裝 foo.rpm。

    ```
    root# rpm -ivh foo.rpm
    ```

* 查詢系統有哪些 已安裝套件，並顯示前 10 項。

    ```bash
    student$ sudo rpm -qa | head
    libgcc-11.2.1-9.4.el9.x86_64
    linux-firmware-whence-20220209-126.el9_0.noarch
    crypto-policies-20220223-1.git5203b41.el9_0.1.noarch
    tzdata-2022a-1.el9_0.noarch
    linux-firmware-20220209-126.el9_0.noarch
    gawk-all-langpacks-5.1.0-6.el9.x86_64
    libssh-config-0.9.6-3.el9.noarch
    libreport-filesystem-2.15.2-6.el9.rocky.0.2.noarch
    dnf-data-4.10.0-5.el9_0.noarch
    ncurses-base-6.2-8.20210508.el9.noarch
    ```

* 已知某一檔案 /usr/lib64/libxml2.so.2，欲查出是屬於哪一套件。

    ```bash
    student$ sudo rpm -qf /usr/lib64/libxml2.so.2
    libxml2-2.9.13-1.el9.x86_64
    ```
* 在 apr-1.7.0-11.el9.x86_64.rpm 裡，在安裝前先列出有哪些檔案會被安裝。

    ```bash
    student$ sudo rpm -ql apr-1.7.0-11.el9.x86_64.rpm
    /usr/lib/.build-id
    /usr/lib/.build-id/09
    /usr/lib/.build-id/09/3f313c88fe52caaeae081468e3bce56ac01d8f
    /usr/lib64/libapr-1.so.0
    /usr/lib64/libapr-1.so.0.7.0
    /usr/share/doc/apr
    /usr/share/doc/apr/CHANGES
    /usr/share/doc/apr/LICENSE
    /usr/share/doc/apr/NOTICE
    /usr/share/doc/apr/README
    /usr/share/doc/apr/README.cmake
    /usr/share/doc/apr/README.deepbind
    /usr/share/doc/apr/README.deepbind.deepbind
    ```
    
* 查出系統中 kernel 套件，其修改的記錄，顯示前 10 行。

    ```bash
    student$ sudo rpm -q --changelog kernel | head
    * Tue May 17 2022 Release Engineering <releng@rockylinux.org> - 5.14.0-70.13.1
    - Porting to 9.0, debranding and Rocky branding with new release pkg (Sherif Nagy)
    - Porting to 9.0, debranding and Rocky branding (Louis Abel)

    * Thu Apr 14 2022 Herton R. Krzesinski <herton@redhat.com> [5.14.0-70.13.1.el9_0]
    - redhat: disable uncommon media device infrastructure (Jarod Wilson) [2074598]
    - netfilter: nf_tables: unregister flowtable hooks on netns exit (Florian Westphal) [2056869]
    - netfilter: nf_tables_offload: incorrect flow offload action array size (Florian Westphal) [2056869] {CVE-2022-25636}
    - netfilter: nf_tables: validate registers coming from userspace. (Phil Sutter) [2065350] {CVE-2022-1015}
    - scsi: qedi: Fix failed disconnect handling (Chris Leech) [2071524]
    ```
    
透過上述示範，可以應用在套件查詢的作業上。