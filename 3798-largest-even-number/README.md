<h2><a href="https://leetcode.com/problems/largest-even-number/">3798. Largest Even Number</a></h2><h3>Easy</h3><hr><p>You are given a string <code>s</code> consisting only of the characters <code>'1'</code> and <code>'2'</code>.</p>

<p>You may delete any number of characters from <code>s</code> without changing the order of the remaining characters.</p>

<p>Return the <strong>largest possible resultant string</strong> that represents an <strong>even</strong> integer. If there is no such string, return the empty string <code>""</code>.</p>

<p>&nbsp;</p>
<p><span class="float-right -my-0.5 ml-2 inline-flex select-none items-center" data-example-lang-controls=""><span role="group" class="inline-flex h-6 items-center rounded-sd-md bg-sd-muted p-0.5" data-example-lang-toggle=""><button type="button" aria-pressed="true" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-sd-border bg-sd-background text-sd-foreground">Original</button><button type="button" aria-pressed="false" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-transparent text-sd-muted-foreground hover:text-sd-foreground">C++</button></span></span><strong class="example">Example 1:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">s = "1112"</span></p>

<p><strong>Output:</strong> <span class="example-io">"1112"</span></p>

<p><strong>Explanation:</strong></p>

<p>The string already represents the largest possible even number, so no deletions are needed.</p>
</div>

<p><strong class="example">Example 2:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">s = "221"</span></p>

<p><strong>Output:</strong> <span class="example-io">"22"</span></p>

<p><strong>Explanation:</strong></p>

<p>Deleting <code>'1'</code> results in the largest possible even number which is equal to 22.</p>
</div>

<p><strong class="example">Example 3:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">s = "1"</span></p>

<p><strong>Output:</strong> <span class="example-io">""</span></p>

<p><strong>Explanation:</strong></p>

<p>There is no way to get an even number.</p>
</div>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= s.length &lt;= 100</code></li>
	<li><code>s</code> consists only of the characters <code>'1'</code> and <code>'2'</code>.</li>
</ul>
