# FFS Structure

## [Superblock](https://github.com/chernetskyi/filesystem/wiki/Superblock)

The superblock contains meta information about the file system. The superblock is located at byte offset 1024 from the beginning of the file, block device or partition formatted with FFS. The superblock is fully located in the first block of the file system - block 0.

## [Block Group Descriptor Table](https://github.com/chernetskyi/filesystem/wiki/Block-Group-Descriptor-Table)

The block group descriptor table is an array of block group descriptors, used to define parameters of every block group. It is located in the block after the superblock - block 1.

## [Inode](https://github.com/chernetskyi/filesystem/wiki/Inode)

The inode is a data structure that describes a file system object such as a file or a directory. Unlike block addresses, inode addresses start at 1.

## [Directory Entry](https://github.com/chernetskyi/filesystem/wiki/Directory-Entry)

Directories are lists of names assigned to inodes. A directory contains an entry for itself, its parent, and each of its children. The root directory is at inode 2.
