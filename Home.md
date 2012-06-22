<p>Research and development initiative</p>

<ul>
<li>focused on creating an asynchronous interaction software framework for developing and testing purposes,</li>
<li>based on the approach of <a href="http://arxiv.org/abs/1204.3372">blind graph rewriting</a>,</li>
<li>using the interfaces by <a href="http://www.opengroup.org/">The Open Group</a> and <a href="http://www.w3.org/">World Wide Web Consortium</a>.</li>
</ul>

For further information, please contact via <a href="mailto:info@euromake.com">e-mail</a>.

<h1>Task statement</h1>

<p>Implements <a href="http://pubs.opengroup.org/onlinepubs/9699919799/">IEEE 1003.1</a> with all the <a href="http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap02.html#tag_02_01_06">options</a> disabled and <a href="http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/limits.h.html#tag_13_24">system limits</a> set to their minimum acceptable values. Implementation is real-time in the sense of implementation-defined system clock which need not correspond to real-time clock.</p>

<h2>Requirements</h2>

<ol>
<li>Implementation supports exactly one user ID, namely 0. Every possible login name (see <code>_POSIX_LOGIN_NAME_MAX</code>) has the same user ID and its home directory set to <code>/</code>. Implementation supports multiple logins.</li>
<li>System boot has finished exactly once before any login until a system crash. Any system crash shall be followed by system reboot.</li>
<li>Implementation has exactly one file system with its root at <code>/</code> which may be non-conforming.</li>
<li>Any actions that are described as producing implementation-defined, unspecified, or undefined results or where implementations may vary as well as use of obsolescent facilities shall immediately be followed by indicating an error message pointing to the relevant area of IEEE 1003.1. System halt shall follow that error when allowed. Otherwise, corresponding utility failure exit shall follow the error unless required to survive.</li>
</ol>

<h1>Rationale</h1>

<p>Since C-Language Development Utilities are optional functionality, and the&nbsp;<code>c99</code>&nbsp;utility is the only way to compile an application, System Interfaces are not required to be actually implemented. That is, mandatory Shell and Utilities are the only functionality which is required to be implemented, of course, in conformance with Base Definitions and System Interfaces.</p>

<p>The file system may be non-conforming (for example, legacy file systems for which <code>_POSIX_NO_TRUNC</code> is false, case-insensitive file systems, or network file systems) because any Strictly Conforming POSIX Application is required to tolerate and permitted to adapt to the presence or absence of optional facilities, and the latter include non-conforming file systems.</p>

<p>Taking into account mandatory IPv4 support and that no other hardware interfaces are specified, the only user interface for UNIX that can be implemented as a Strictly Conforming POSIX Application is a Web terminal. System clock is not required to correspond to wall clock in order to allow implementation to stop background processes when no login is being used.</p>

<p>Implementation is required to follow the limitations in order to produce environment for developing and testing a Strictly Conforming POSIX Application. However, implementation may have a separate mode with different limitations and some optional facilities enabled for other applications.</p>