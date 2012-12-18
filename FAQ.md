<pre>
Q: Why should we monitor JBoss? We just check that the process is running!
A: If you ask, then you shouldn’t. Ignorance is a bliss.
</pre>

<pre>
Q: I'm getting errors/warnings deploying Buzz to EAP_4.3.0.GA and SOA-P_4.3.0.
A: This is a known problem (https://github.com/AndersWelen/Buzz/issues/3,
   https://github.com/AndersWelen/Buzz/issues/4). Just ignore the message at startup.
   Buzz tries to load classes that only are available in JBoss 7. Everything should work anyhow.
</pre>