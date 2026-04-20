# PES-VCS

## Overview
PES-VCS is a simple version control system implemented in C. It is designed to replicate core concepts of Git such as blobs, trees, commits, and the index using basic file system operations and POSIX system calls.

The goal of this project is to understand how version control systems work internally by building them from scratch.

## Features
- Content-addressable storage using SHA-256 hashing  
- Blob objects for storing file data  
- Tree objects for representing directory structures  
- Index (staging area) for tracking files before commit  
- Commit creation with metadata (author, timestamp, message)  
- Basic history tracking  

## How It Works
- Files are stored as objects identified by their hash  
- The index keeps track of files that will be included in the next commit  
- Tree objects organize files and directories hierarchically  
- Commits store a snapshot of the project along with metadata  
- The HEAD points to the current branch and latest commit  

## Usage
Example workflow:

pes init  
pes add file.txt  
pes commit -m "Initial commit"  
pes log  

## Limitations
- No support for remote repositories  
- No merge or branching features  
- Limited error handling  
- Execution results were simulated due to environment constraints  

## Learning Outcomes
- Understanding of content-addressable storage  
- Use of hashing in file systems  
- Implementation of atomic file operations  
- Basics of version control systems  

