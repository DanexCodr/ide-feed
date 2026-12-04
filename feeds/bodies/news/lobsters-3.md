Windows XP turns<sup></sup> 25 very soon.Windows XP anniversaryI was writing this in Sept 2026, as of time of editing, XP is 25 and many weeks old It came out on the 25th of October 2001, a lot of people learned what a computer is on it, maybe not for the best as I [argued](https://lr0.org/diary/2025-11-25/#qyuh7gs0ksk0) before.

Six years ago an image board user [leaked](https://web.archive.org/web/20210929071344/https://www.theverge.com/2020/9/25/21455655/microsoft-windows-xp-source-code-leak) Windows Server 2003 source code along with other older leaks and I was expecting to read some kind of analysis and people digging into it, perhaps someone finally validating claims about the NSA backdoor or some fun readings, kind of Computer History Museum stuff. I really enjoy reading historical code, especially now that most code I read is LLM generated, I was expecting someone doing something with that leak very soon, but so far all what I could find are low-quality videos showing funny comments in the source code and looking for curses.

## Abandoned projects

Windows XP shell has an unshipped alternative to the familiar Start menu, behind a build flag called `FEATURE_STARTPAGE`, a full-screen "Start page prototype", written in [DirectUI](https://betawiki.net/wiki/DirectUI). Press Start and, instead of a menu, the desktop rises over your open windows as a page with "Welcome" and your name in large Trebuchet, reminded me a bit of the beloved Windows 8 [Metro](https://en.wikipedia.org/wiki/Metro_(design_language)) Start Menu. It stays off unless a registry value called `FaultID` is set to 101. The comments say FaultID is a decoy. They picked 101 because it would be hard to guess.

```cpp
// FaultID is a decoy so that hackers won't think of trying to enable this feature.
LONG lRet = SHRegGetUSValue(REGSTR_PATH_EXPLORER, TEXT("FaultID"), &dwType, &dwData, &cbData, FALSE, &dwDefault, sizeof(dwDefault));
if (lRet == ERROR_SUCCESS && dwData == 101)  // Some random value not easily guessed
    s_fEnabled = TRUE;
else
    s_fEnabled = FALSE;
```

One detail if you were thinking of trying this on a copy of XP. Explorer checks FaultID. It still needs a build with `FEATURE_STARTPAGE` defined for there to be anything to switch on. I don't see one in the tree, which as far as I can tell rules out the page in retail XP.

For the version on my blog I had the original artwork and the markup for the page. The rest is a browser putting it on the screen. I put the familiar XP panel next to the reconstructed page.

I was talking about alternative Start menus, but even the Start button could have looked quite different. There is a theme under `shell/themes/themedir/candy` where you get a rounded Start button, glassy little radio buttons and push buttons that look like shiny capsules. It looks an awful lot like early Mac OS X to me, especially beside the blue and green of XP. Apple [introduced Aqua in January 2000](https://www.apple.com/newsroom/2000/01/05Apple-Unveils-Mac-OS-X/). The date in Candy's metadata is July 13, 2000, for the last update.

```ini
[documentation]
DisplayName = Candy
LastUpdated = 07/13/00
ToolTip = Ryan's Candy Skeme (for internal use only)
Author = t-ryanb
Company = Microsoft Corporation
Copyright = Copyright © Microsoft Corporation, 2000
URL = http://www.microsoft.com
Version = .10
Description = Whistler skin with eye candy
```

In the blog demo the pictures are from Candy and Luna. I put together the controls I had images for, so you can hold the button down or move the mouse over it, tick the checkbox, etc. The browser still does the layout and the text (on a smaller screen it's just a picture). There's been [coverage of Candy since the 2020 leak](https://www.macrumors.com/2020/09/26/microsoft-macos-aqua-windows-xp/). The source gives little indication why work on Candy stopped.

Window text

Candy (internal)

There is actually a note of that kind in `shell/ext/neptune`, three lines somebody left to explain the continued existence of a whole directory. Even at the time they figured the code probably wouldn't compile. They hung on to it “if we ever want to pillage it”.

```text
This directory is for long-term storage of old code from the Neptune project.
This code probably doesn't compile; it isn't intended to.  It's here so that
the work we did then isn't lost if we ever want to pillage it.
```

One thing they might have wanted again was the bit that lets you take files and folders in the shell and copy them to a WebDAV server. You even get the address of somebody's test server, `http://aidanl:8088/dav/aidanl/`. The little driver gathers up the files and folders, makes a `DAVStorage` object for that address and copies them into it.

Suppose all your data lived on the server. What would you keep on the PC? [Ben Slivka](https://benslivka.com/about/), who did the RedShark prototype in 1998 with [Joe Belfiore](https://en.wikipedia.org/wiki/Joe_Belfiore) and [Steve Capps](https://en.wikipedia.org/wiki/Steve_Capps), [describes a secure cache](https://benslivka.com/2020/11/20/before-slack-and-teams-the-windows-service-1998/) you could work with even if the connection went down. In their Neptune service you'd organise your work into projects. Reading the [mail from February 1999](https://www.justice.gov/atr/media/758906/dl?inline=), I don't think the fight was really over the cache. Brad Schick opened the discussion by asking who Neptune should serve.

> … target AOL customers …

Schick circulated a memo proposing a shift away from the existing Windows market. [Brad Schick, February 7, 1999, page 4](https://www.justice.gov/atr/media/758906/dl?inline=#page=4).

Slivka thought they were going to lose if they tried to win the Internet through Windows.

> … win the Internet using Windows is a losing strategy.

He agreed with Schick and wanted separate mandates for the Windows and Internet teams. They could still work together where it helped both. [Ben Slivka, February 10, 1999, page 3](https://www.justice.gov/atr/media/758906/dl?inline=#page=3).

Brad Silverberg wanted the team to set its release schedule without taking on Windows's compatibility obligations.

> … compatible with existing apps […] windows release schedules …

Silverberg asked whether Neptune would have to run applications like Office. He thought the project needed a separate name and an independent team so it could address the needs of connected consumers and ship without waiting for the next Windows release. He pointed to Internet Explorer as a precedent for releasing separately. [Brad Silverberg, February 14, 1999, pages 2–3](https://www.justice.gov/atr/media/758906/dl?inline=#page=3).

David Cole wanted the connected experience in Windows itself.

> … simple connected user experience in Windows.

Cole wanted that experience available to all Windows users and said the IE team was calling it IE 5.5. He used Neptune for the broader work of making PCs simpler and more useful. He supported doing both. [David Cole, February 10, 1999, pages 3–4](https://www.justice.gov/atr/media/758906/dl?inline=#page=3).

## Abandoned web

Some of the web stuff is even older. In `multimedia/danim/doc/homepage` there's Microsoft's homepage for ActiveVRML, and the bit of animation they used their web language for there was a blinking star. They had a much wider use in mind, you can see it in the [1996 research report](https://conal.net/papers/ActiveVRML/). An image or a sound or some geometry could have a value that varied with time. If I were making an animation I could describe continuous motion and discrete events, then leave the work of producing the frames to the engine. The star on their page takes two definitions.

```text
starImage(x, y, delay) =
    let
        s0 = dimImage    until after(delay) => function(x) . s1;
        s1 = brightImage until after(0.25) => function(x) . s0;
    in
        transformImage(
            translate(
                x * backXSize,
                y * backYSize
            ),
            s0
        );
```

One is `s0`, the dim star, which waits for a delay and becomes `s1`. The other is s1, the bright star, which waits a quarter of a second and becomes s0 again. Those dated web graphics also have a place in the history of functional reactive programming. Conal Elliott [wrote in 1997](https://conal.net/papers/dsl97/dsl97.html) that ActiveVRML was where both Fran and DirectAnimation came from. With Fran the idea went into Haskell and what we'd call functional reactive programming. With DirectAnimation you could use some of the same ideas alongside imperative programming from a mainstream language. That one ended up being bundled with Internet Explorer.

I reconstructed the homepage from its original images and the timings in that script.

In [July 1998](https://news.microsoft.com/source/1998/07/21/microsoft-announces-chromeffects-software-development-kit/) Microsoft proposed putting HTML on the faces of a cube. You could turn it to find something else to read, and the menu bars could bend out of your way. The name was Chromeffects and it was an add-on for Windows 98. You wrote the page in HTML and XML and got animation, sound and 3D from DirectX. Come November, Microsoft said it was [stepping back to rethink Chromeffects](https://www.theregister.com/on-prem/1998/11/13/microsoft-moves-chromeffects-onto-back-burner/477678) after hearing from developers. Its Windows source sits in `multimedia/danim/src/lm/chrome`.

```cpp
// File: factory.cpp
// Author: jeff ort
// Date Created: Sept 26, 1998
//
// Abstract: Implementation of CCrBehaviorFactory object which implements
//           the chromeffects factory for DHTML behaviors
//
// Modification List:
// Date     Author      Change
// 09/26/98 jeffort     Created this file
// 10/21/98 jeffort     Changed FindBehavior from using class to using the tag
//                      to determine the behavior type being created
// 11/12/98 markhal     FindBehavior now accepts null arguments
```

## Classic spam filter

Outlook Express has, in `inetcore/outlookexpress/oejunk`, a machine-learned spam filter from 1998. Robert Rounthwaite's header describes a support vector machine that checks the mail as it comes in.

```cpp
/*

  SVMHANDLER.CPP
  (c) copyright 1998 Microsoft Corp

  Contains the class encapsulating the Support Vector Machine used to do on the fly spam detection
```

The model, `junkmail.lko`, is a plain text file with four constants for a sigmoid (the engine reads two of them), a threshold that's subtracted from the score before the sigmoid, three cut-offs for the sensitivity setting (the default, the strictest and the loosest; the two settings in between are halfway points), and 1,264 weighted features: 1,230 words and phrases to look for in the body, 22 in the subject, and 12 hand-written rules.

```text
aa =  1.000000 bb =  0.000000 cc =  -5.825104 dd =  -3.615463
Threshold =  1.090667 dThresh =  0.990028
mThresh =  0.999978 lThresh =  0.986543
NumDim = 1264
Weights
-0.717402  5:16
 0.323676  1:4:FREE
 0.319125  1:5:MONEY
 0.380937  1:6:REMOVE
-0.306643  2:2:RE
```

In that file you can tell where a word has to appear by the number at the start of the feature. For example `1:` is something to look for in the body of the message, `2:` in the subject line, `5:` is one of their hand-written rules. All the engine does with the features that turned up is total their weights and subtract the threshold. Have a look at the end of `_DblDoSVMCalc` and there's the conversion of that number x to 1/(1 + e^(cx + d)).

```cpp
// Apply threshold;
dblAccum -= m_dblThresh;

// Apply sigmoid
dblResult = (1 / (1 + exp((m_dblCC * dblAccum) + m_dblDD)));

return dblResult;
```

There happen to be two numbers in there worth looking up, `cc = -5.825104` and `dd = -3.615463`. They're the constants this filter uses for what is now the standard Platt scaling of an SVM score into a probability. John Platt actually came up with the scaling for this filter if you go by [David Heckerman's memoir](https://arxiv.org/abs/2302.05449). In the [1998 paper](https://cdn.aaai.org/Workshops/1998/WS-98-05/WS98-05-009.pdf) by Heckerman, Eric Horvitz, Susan Dumais and Mehran Sahami, the filter was naive Bayes. Many of the features are already there in the paper. The SVM did a better job, hence Platt's version in the source. It makes for a nice record of email at the time too, because FREE, MONEY, REMOVE, !!! and OPPORTUNITY were votes for junk, while EDU, THANKS and FORWARDED went the other way. The strongest feature they had was being addressed to you directly (-0.717).

In XP's Outlook Express the settings page is still there. Put a non-zero value under the meaningless name `bhgcc` in `HKLM\Software\Microsoft\Outlook Express\5.0`, and a Junk Mail page appears in the message rules. Outlook Express checks once as it starts up (`c_szRegJunkMailOn` is the string `"bhgcc"`, and Athena was Outlook Express's code name).

```cpp
void _CheckForJunkMail()
{
    HKEY hkey;
    DWORD dw=0, cb;

    if (ERROR_SUCCESS == RegOpenKeyEx(HKEY_LOCAL_MACHINE, c_szRegRoot, 0, KEY_QUERY_VALUE, &hkey))
    {
        cb = sizeof(dw);
        RegQueryValueEx(hkey, c_szRegJunkMailOn, 0, NULL, (LPBYTE)&dw, &cb);

        if (dw)
            g_dwAthenaMode |= MODE_JUNKMAIL;

        RegCloseKey(hkey);
    }

}
```

XP's setup deletes `oejunk.dll` and its model, `junkmail.lko`, when it installs Outlook Express, and the model is commented out of the install package under `CONDITIONAL_JUNKMAIL`. But XP's upgrade database lists an oejunk.dll among Internet Explorer 5's files and a 28,370-byte junkmail.lko among the system files of Windows 98 Second Edition, and the model in this tree is 27,099 bytes with Unix line endings, exactly 28,370 with Windows ones, with the same checksum setup records. So the filter a lawsuit took out of Outlook Express very probably went out anyway, switched off, with Windows 98 Second Edition in 1999. Microsoft finally shipped machine-learned spam filtering in MSN 8 in 2002, because, Heckerman writes, a programmer on that team found the old code and sneaked it in.

## About the backdoor

Of all the stories I had in mind when I started looking at the leak, the NSA one seemed the easiest to put a question to. A very odd name had once fallen out of a Microsoft binary. What did the thing with that name actually do?

That accusation is `_NSAKEY`. In 1999 a researcher poking at a Windows NT service pack found that the part of Windows that checks cryptographic modules carried two public keys, and that a leftover debug symbol had named the second one `_NSAKEY`. The possibility that Microsoft had given the NSA a separate signing key quickly made news around the world. Microsoft said the second key was a backup in case the first was ever lost, and that its name came from work on export rules. The name alone couldn't establish who held the corresponding private key.

```c
    if (CRYPT_SUCCEED == (fRet = CheckSignature(rgbKey, 128, pbSig,
                                                cbSig, pbHash, fUnknownLen)))
    {
        fRet = TRUE;
        goto Ret;
    }

#ifdef MS_INTERNAL_KEY
    if (CRYPT_SUCCEED == (fRet = CheckSignature(rgbMSKey, 128, pbSig,
                                                cbSig, pbHash, fUnknownLen)))
    {
        fRet = TRUE;
        goto Ret;
    }
#endif

    if (CRYPT_SUCCEED == (fRet = CheckSignature(rgbKey2, 128, pbSig,
                                                cbSig, pbHash, fUnknownLen)))
    {
        fRet = TRUE;
        goto Ret;
    }
```

Nothing around `KEY2` calls it a backup, an escrow, a spare or the NSA's. I couldn't find the string `nsakey` in this tree. The change log starts in December 1994, records “Increased signature key to 1024 bits” in April 1995 and “Added Microsoft's signing key” that September. It doesn't say when or why the second one came along. Both are public keys for verifying signatures. Seeing them in Windows tells us nothing about decrypting somebody's data, and the public half doesn't identify the custodian of the private half. Microsoft's backup explanation fits what I found, but I can't prove it from this code.

What you can find a government doing in Windows is deciding where people may encrypt things. NTLM once looked up the default locale in `IsEncryptionPermitted`. Standard French as the language or France as the country was enough for it to decline encryption. Whoever maintained the code put the paperwork right next to it, “permission to remove FRANCE check obtained 08-21-1999”.

```cpp
//
// sfield: permission to remove FRANCE check obtained 08-21-1999
//

#if 0
```

By the time of this source the routine returned true on every machine. The old test was still there, excluded from the build, and the description still said to check France. [French rules had changed that March](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006426808/2022-10-07) to allow the use and import of systems up to 128 bits under specified conditions. I don't know whose approval the note referred to in August. A function with practically nothing left to do had kept the date the restriction came out.

An American export restriction survives in the Windows service for protecting an application's stored secrets, DPAPI. In `GetSaltForExportControl` the programmer describes the defect in the key Windows has just derived. The thing could have more than forty secret bits.

```cpp
// USEC -- (US Export Controls)
DWORD GetSaltForExportControl(
        HCRYPTPROV  hProv,
        HCRYPTKEY   hKey,
        PBYTE*      ppbSalt,
        DWORD*      pcbSalt)

{
    DWORD dwRet;

    // fix bug: derived keys will be > 40 bits in length

    // fix is to stomp derived key with exposed salt (Provider knows what is legal!!)
```

The provider supplied the allowable amount of salt. Windows supplied fresh random bytes for it, then saved those bytes with the result, so whoever had the encrypted data had that part too. A provider without salt support gave the helper nothing to replace. It mattered which provider and key type were in use, and DPAPI here already defaulted to 3DES. On [January 18, 2000](https://news.microsoft.com/source/2000/01/18/windows-2000-to-deliver-128-bit-encryption-abroad/) Microsoft announced that the relaxed American rules let it put 128-bit encryption in Windows 2000 for customers worldwide. There's a [Mozilla announcement with the same date](https://blog.mozilla.org/press/2000/01/open-source-development-of-security-products-possible-worldwide-enhancing-security-and-privacy-for-e-commerce-and-communication/) that I think puts the old regime rather well. People working on the browser could finally publish the security source and accept changes from developers abroad.

## The blue screen

The file responsible for the blue screen is `base/ntos/ke/bugcheck.c`, although if you go by what Mark Lucovsky put at the top of the file back in 1990 you would think you were reading stubs.c. `KeBugCheck2` stops the other processors and takes over the display. The blue part is literally a rectangle, 640 by 480, and it sets white as the colour for printing on it.

```c
if (InbvIsBootDriverInstalled()) {

    InbvAcquireDisplayOwnership();

    InbvResetDisplay();
    InbvSolidColorFill(0,0,639,479,4); // make the screen blue
    InbvSetTextColor(15);
    InbvInstallDisplayStringFilter((INBV_DISPLAY_STRING_FILTER)NULL);
    InbvEnableDisplayString(TRUE);     // enable display string
    InbvSetScrollRegion(0,0,639,475);  // set to use entire screen
}
```

Something I like about the big names printed on that screen is that you can go looking for the error message and be looking in exactly the right place and still find an empty line. Open `base/ntos/nls/bugcodes.mc` at 0x7A, for instance. That's an empty English message, one of 160 in a list of 227 fatal codes. The detail you need to know is in another program altogether, `sdktools/mc`, which builds the messages and substitutes the name when there's nothing else to use. Go down one entry to 0x7B (Windows can't find the disk it needs to start) and there's advice written for the user. When you get that one you don't see the name. Whether someone had intended to write all 160 messages and never got around to it, I have no idea.

```text
MessageId=0x007A Facility=Kernel Severity=Fatal SymbolicName=KERNEL_DATA_INPAGE_ERROR
Language=English
.

MessageId=0x007B Facility=Kernel Severity=Fatal SymbolicName=INACCESSIBLE_BOOT_DEVICE
Language=English
Check for viruses on your computer. Remove any newly installed
hard drives or hard drive controllers. Check your hard drive
to make sure it is properly configured and terminated.
Run CHKDSK /F to check for hard drive corruption, and then
restart your computer.
.
```

Another thing about looking up a blue screen is quite a lot of the diagnosis has happened before you ever get to see it. Suppose the original error was `IRQL_NOT_LESS_OR_EQUAL`, 0xA. KeBugCheck2 has the address of the instruction that went wrong. Its first checks are for instructions in the pool and system-PTE allocators, which can change the number to one of three codes saying a driver corrupted something. If it was an instruction in a driver you get `DRIVER_IRQL_NOT_LESS_OR_EQUAL`, 0xD1. There's another possibility, that the instruction really is in the kernel but the memory it touched belongs to a driver. For this one you get 0xD3 and the filename goes on screen.

```c
case IRQL_NOT_LESS_OR_EQUAL:

    ExecutionAddress = (PVOID)BugCheckParameter4;

    if (ExecutionAddress >= ExPoolCodeStart && ExecutionAddress < ExPoolCodeEnd) {
        KiBugCheckData[0] = DRIVER_CORRUPTED_EXPOOL;
    }
    else if (ExecutionAddress >= MmPoolCodeStart && ExecutionAddress < MmPoolCodeEnd) {
        KiBugCheckData[0] = DRIVER_CORRUPTED_MMPOOL;
    }
    else if (ExecutionAddress >= MmPteCodeStart && ExecutionAddress < MmPteCodeEnd) {
        KiBugCheckData[0] = DRIVER_CORRUPTED_SYSPTES;
    }
```

It does much the same with a page fault. What you saw on the screen was already somebody's theory about whose fault it was. Now suppose the screen said `0x0000008E`. You restart and there's [1000008e](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-0x1000008e--kernel-mode-exception-not-handled-m) in that little “Windows has recovered from a serious error” report. It was the same crash both times. XP, once it had finished drawing the screen, added a flag (0x10000000) to certain codes when writing out a small memory dump. In Microsoft's documentation you can find the second number under the old name with an _M on the end.

There's at least one case where it knows exactly whom to blame. The PS/2 keyboard driver on a [suitably configured XP machine](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/forcing-a-system-crash-from-the-keyboard) let the operator request a crash dump. Its code is 0xE2, `MANUALLY_INITIATED_CRASH`. The English message reads “The end-user manually generated the crashdump.”

## Abandoned Talisman

How much of a graphics workstation could you get into a cheap PC? [Microsoft's 1996 answer was Talisman](https://www.microsoft.com/en-us/research/publication/talisman-commodity-realtime-3d-graphics-for-the-pc/), which saved some of the work of drawing a 3D scene by keeping pictures of the objects in it. Objects would be rendered into separate image layers. Between fresh 3D renders, hardware could move, rotate, scale and skew those layers, then composite them at the display's refresh rate.

The XP tree preserves substantial unfinished DirectDraw work for that model. `ddsprite.c` has over three thousand lines implementing `SetSpriteDisplayList`, that was checking transforms, filtering and alpha support, clipping sprites, and collecting the sprites from different windows into a master list for the driver. A nearby colour-key check in `ddsckey.c` was disabled with the explanation "Talisman overlay sprite might not use overlay surface!" But `ddsprite.c` is commented out of the source list, and the callback that would expose the operation is behind `POSTPONED2`.

```cpp
#ifdef POSTPONED2
    ddSurface7Callbacks.AlphaBlt = (LPVOID)DD_Surface_AlphaBlt;
    ddSurface7Callbacks.SetSpriteDisplayList = (LPVOID)DD_Surface_SetSpriteDisplayList;
    ddSurface7Callbacks.Resize = (LPVOID)DD_Surface_Resize;
#endif //POSTPONED2
```

John Carmack had tried a similar shortcut in Quake. In a [1997 interview](https://github.com/floodyberry/carmack/blob/master/interview_files/johnc_interview_19971125_00.txt) he described saving a rendered model as a sprite and putting the same picture up again in the next frame. It worked for too few frames before they had to draw the model again. He also argued that faster, cheaper memory had weakened Talisman's original premise. Asked what Microsoft should do with it, he said, "It should just quietly go away."

Even with Carmack's objection you can see how much work had already gone into it. For instance, each application could supply sprites, and Windows had to gather them up before giving the driver the list.

## A lot of XP was a web page

By 2001 there were web pages in all sorts of places you wouldn't have thought to open in IE. User Accounts is one. The first-run screens, Help and Support, System Restore, Remote Assistance and the photo publishing wizards are others. Even the Find and Print Preview dialogs in IE use its engine this way. The pages are HTML with script that can ask C++ objects to do things for them. You see some of the pages loose on disk. For the ones built into DLLs and EXEs the resource scripts list 345 entries marked HTML, which includes things like a stylesheet or an image so you shouldn't read that as 345 pages. This is also where you run into a limit of what got leaked. JScript, VBScript, Windows Script Host, MSXML, you can read their interfaces, but try following one of those into the actual engine. In the case of XMLHTTP my one lead is a WinHTTP source file thanking the MSXML people for the code. The path it gives starts with `inetcore\xml`, which is missing.

```text
* Much of this code was stolen from our Xml-Http friends over in
* inetcore\xml\http\xmlhttp.cxx. Thanks very much!
```

There are 253 HTML files in `base/ntsetup/oobe`, where the first-run setup lives. The XP build uses them to make 122 pages. According to the notes they were ported "from the Millenium source tree", so there's some Windows Me you're looking at on your first XP boot. I don't know why these pages and their scripts all need a pass through the C preprocessor before they're ready for the CD. None has a `#if` or even a `#include`. About all I can see it doing here is stripping the comments. There are also 122 names the scripts on those pages can ask for on `window.external`. `HasTablet`, `CalledFromMsn` and `InHighContrastMode` are the sort of things setup wants to know. `PlayBackgroundMusic` is something it wants done. Twelve names give it another object, and for each of those some C++ programmer had to write the table saying which names that object answers to.

```cpp
DISPATCHLIST SystemClockExternalInterface[] =
{
    { L"set_TimeZone",          DISPID_SYSTEMCLOCK_SETTIMEZONE          },
    { L"set_Time",              DISPID_SYSTEMCLOCK_SETTIME              },
    { L"set_Date",              DISPID_SYSTEMCLOCK_SETDATE              },

    // new oobe2 methods below, others are currently unused

    { L"Init",                  DISPID_SYSTEMCLOCK_INIT                 },
    { L"get_AllTimeZones",      DISPID_SYSTEMCLOCK_GETALLTIMEZONES      },
    { L"get_TimeZoneIdx",       DISPID_SYSTEMCLOCK_GETTIMEZONEIDX       },
    { L"set_TimeZoneIdx",       DISPID_SYSTEMCLOCK_SETTIMEZONEIDX       },
    { L"set_AutoDaylight",      DISPID_SYSTEMCLOCK_SETAUTODAYLIGHT      },
    { L"get_AutoDaylight",      DISPID_SYSTEMCLOCK_GETAUTODAYLIGHT      },
    { L"get_DaylightEnabled",   DISPID_SYSTEMCLOCK_GETDAYLIGHT_ENABLED  },
    { L"get_TimeZonewasPreset", DISPID_SYSTEMCLOCK_GETTIMEZONEWASPRESET }
};
```

Take `get_AllTimeZones`. You might expect a list of names to fill the box with. It hands the page one string with the OPTION tags around all the time zones already, so into the select box it goes.

```html
<script language="javascript">
document.write(window.parent.external.SystemClock.get_AllTimeZones);
</script>
```

If you remember the little question mark that talked you through setup, its lines of dialogue account for 7,185 lines of JScript, including 751 calls to `Agent_Speak`. What do you do about the speech balloon in a language for which you haven't got a speech engine? In Chinese and Japanese they padded the line with zero-width spaces to give you time to read it. Even the music starts in JScript. A call to `window.external.PlayBackgroundMusic()` points an embedded Windows Media Player at `title.wma`. The design note wanted people to be able to develop a module “with little help from OOBE development”. PC makers even had an OEM API for replacing the question mark with a character they chose. The people writing the main page had plenty of trouble. Four times they explain in a comment that they had to resort to a hack to make the selected item in a menu visible. Farther on somebody has added “these hacks dont work anymore”.

User Accounts came out of the control-panel file `nusrmgr.cpl` as an HTML Application. That is a page you run as a program with `mshta.exe`. There's no browser window around it. You saw this one on Home or on a Professional machine outside a domain. On 64-bit Windows and in the other cases you got the old dialog. One detail I like in the HTML version is where it puts the window sizing. It asks for at most 730 by 530 pixels before the declaration that makes the page an application. If you reversed those two you'd see the window change size.

```html
  // Set the initial size of the window.  This must come before
  // the HTA:APPLICATION tag, otherwise we'd see the window resize
  var cxWidth  = Math.min(730, screen.availWidth);
  var cyHeight = Math.min(530, screen.availHeight);
  window.resizeTo(cxWidth, cyHeight);
  window.moveTo((screen.availWidth - cxWidth) / 2, (screen.availHeight - cyHeight) / 4);
</SCRIPT>

<HTA:APPLICATION
  id=idUM
  applicationName="User Account Manager"
  contextMenu=no
  icon=users.ico
  scroll=no
  scrollFlat=yes
  selection=no
  singleInstance=yes
  version=1.0
  innerBorder=on
/>
```

What became of an HTML attribute once the browser had read it? In this page `scroll` and `scrollFlat` set flags on the hosted browser. Others can go right down to an ordinary Win32 window style. Trident defines `caption=yes` as `WS_CAPTION`, though User Accounts doesn't use that one. The Franklin Gothic for the headings is in the page. To get the colours right under Luna, a page behaviour asks the theme manager for the current scheme and loads `cpwebvw.css` from the theme DLL. The blue, olive green and silver versions thus come with different instructions for colouring the same page.

One of the User Accounts tasks is an offer to associate your local login with a .NET Passport. The wizard could save the credentials, so the online identity would work for single sign-on. In WinInet, the Windows HTTP client, the constructor tests for `Whistler`, XP's name during development. It clears _fDisableTweener there and sets it on older systems. Clear the disable flag and Passport 1.4 is supported by default.

```cpp
if (GlobalPlatformWhistler)
{
    _fDisableTweener = FALSE; // Tweener (Passport1.4 is enabled by default for Windows XP)
}
else
{
    _fDisableTweener = TRUE; // by default disable Tweener for downlevels
}
```

You still had to agree to the association in the wizard. For some idea why that particular offer was sitting next to the ordinary account settings, look at Microsoft's [March 2001](https://news.microsoft.com/source/2001/03/19/microsofts-bill-gates-previews-new-hailstorm-technologies-to-usher-in-new-era-of-more-consistent-personalized-and-user-centric-experiences/) announcement of HailStorm, subsequently .NET My Services. Passport was to establish who you were. Your calendar, contacts and documents could then be made available to programs on whichever device you were at, including an XP computer.

The consumer service Microsoft meant to host itself was [shelved in 2002](https://sites.cc.gatech.edu/computing/acmnews/msg00253.html). The New York Times spoke to Microsoft's Charles Fitzgerald about the change. Passport survived it. In 2005 the company's identity architect [Kim Cameron made the distinction](https://www.identityblog.com/?p=352) quite nicely. On MSN, Microsoft was already in a relationship with the customer. On another company's site neither the proprietor nor the customer particularly wanted to bring Microsoft into it. In Cameron's judgment, “Passport failed in its mission of being an identity system for the Internet.” The client code for that mission had made it into Control Panel.

```xml
<Mars_App>
   <!-- the "Panels" tag contains all panels that will be created initially -->
   <Panels>
      <!-- here's our cool DHTML dynamic content -->
      <Panel PanelType="Trident" Trusted="true">
         <Name>Contents</Name>
         <Layout>
            <Position>Window</Position>
         </Layout>
         <StartUrl>res://rstrui.exe/start.htm</StartUrl>
      </Panel>
   </Panels>
```

System Restore's scriptable object, `CRestoreShell`, has called itself "merely a dummy ActiveX control" since the XP rewrite, a wrapper in front of the class that does the work. A behaviour on the pages cancels F5, Ctrl+N, dragging and text selection everywhere, and the context menu and Backspace outside text boxes.

```js
switch ( event.keyCode )
{
case VK_F5 :    // Disable refresh!
{
    event.cancelBubble = true;
    event.returnValue =  false;
    return false;
}

case VK_N :
{
    if( event.ctrlKey == true )
    {
        event.cancelBubble = true;
        event.returnValue =  false;
        return false;
    }
    break;
```

The calendar with the restore dates in bold is a general-purpose calendar behaviour from 1999, forked for System Restore with a numbered list of "Changes for SR UI" at the top. Help and Support uses five Mars panels, and its pages come from `hcp://system/`. It needed a fix inside IE itself. After a redraw bug moved its navigation bar a few pixels, IE6 learned to recognise the Help Center (a flag called `_fInWindowsXP_HSS`) and skip drawing a border for it. The email approving the fix is pasted into an interface file, ending "!!NEVER!! change GUID for SID_SMarsPanel and IMarsPanel." Remote Assistance is 69 more HTML files, under the code name Salem.

XP was also moving away from all this. Windows 98, Me and 2000 drew folders with HTML templates called `folder.htt`, and XP replaced them with native task panes in DirectUI, the markup from the Start page prototype. If an administrator switched the old view back on, Explorer hashed a folder's template and compared it with 18 MD5 fingerprints of the stock 98, Me and 2000 ones, so it could swap those for the new view and leave customised ones alone. By SP1 even Add or Remove Programs had a DirectUI version, with the old HTML one still compiled in beside it.

The browser's place inside Windows was also being negotiated in court. XP SP1 added Set Program Access and Defaults, the Add or Remove Programs page for choosing competing browsers and other programs and hiding access to Microsoft's equivalents. Microsoft's [SP1 announcement](https://news.microsoft.com/source/2002/08/29/microsoft-windows-xp-service-pack-provides-enhanced-user-experience/) explicitly ties these changes to its antitrust settlement. The implementation leaves a very literal trace. Hiding Internet Explorer sets the hidden and system attributes on `iexplore.exe`, while leaving it on disk. That decision then has to spread through the rest of the shell. The code that supplies Open With's applications checks for those attributes before offering IE.

```cpp
//  however, if the EXE has been marked as superhidden, 
//  then the consent decree UI has hidden the app
//  and it should not show up under the open with either
if (fRet)
{
    fRet = !(IS_SYSTEM_HIDDEN(GetFileAttributes(szExe)));
}
```

"Consent decree UI" is a comment in the file-association code. A legal remedy has become a test of two filesystem attribute bits.

But another path in the same shell shows how much work it took to make a default browser mean what it said. A music folder's task pane offered "Shop for music online". Its handler gets the shopping URL and passes it to the current shell browser.

```cpp
// Nope - look for the regular music buy URL
hr = pThis->_GetShoppingBrowsePidl(pv, psiItemArray, pbc, &c_BuyMusic, &pidl);
if (SUCCEEDED(hr))
{
    hr = pThis->_BrowseObject(pidl, SBSP_NEWBROWSER);           
    ILFree(pidl);
}
```

`_BrowseObject` asks the current shell browser to navigate, with `SBSP_NEWBROWSER` requesting a new window. Following the call takes you through `shdocvw` into Windows's browser-frame machinery. It can reuse an existing built-in window or create one. It does not go through the user's registered alternative browser. On [15 January 2004](https://www.justice.gov/archive/atr/public/press_releases/2004/202109.htm), the Justice Department identified this exact shopping task as violating Section III.H of the final judgment because it opened IE even when the user had selected Netscape, Opera or Mozilla. Microsoft agreed to remove the override, without necessarily accepting the Department's interpretation. This SP1 tree predates that remedy. The distinction between opening a URL and telling the built-in browser to navigate it ended up in a federal compliance advisory.

The script ran on the same objects web developers were using at the time, and some of it is recognisable. `XMLHttpRequest` is in the published interface definitions as a 14-member COM interface, much of it recognisable in today's API. Two members the web never took up were `responseBody` and `responseStream`. In `inetcore/webcontrols` there's a 374-line behaviour from 2000 that turns an element into a web-service client, calling SOAP services asynchronously through XMLHTTP. It isn't part of the XP build, and it looks like an early version of the WebService behaviour Microsoft later offered as a download.

```js
var fAsync = mode == "async";
__aryCall[iC].xmlHttp.open("POST", oService.soap.uri, fAsync);
__aryCall[iC].xmlHttp.setRequestHeader("SOAPAction",
                            oService.soap.methods[args[1]].soapAction);
__aryCall[iC].xmlHttp.setRequestHeader("Content-Type", "text/xml");

var szPayload = "<?xml version='1.0'?>"
        + "<Envelope xmlns='http://schemas.xmlsoap.org/soap/envelope/'>"
        + "<Body>"
        + szParams
        + "</Body>"
        + "</Envelope>";

if (fAsync)
{
    __aryCall[iC].xmlHttp.send(szPayload);
    __aryCall[iC].xmlHttp.onreadystatechange = getResult;
}
```

That's the pattern that got named AJAX five years later. It does set `onreadystatechange` after calling `send()`, though, the reverse of the usual order. The rest of IE6 is here too, and it explains a few things web developers remember. Its browser shell replaced a server's error page with a "friendly" page it generated when the body was 512 bytes or shorter (256 for a few codes), which is why people padded their custom 404 pages with junk.

```cpp
//
// When an http error occurs the server generally returns a page.  The
// threshold value this function returns is used to determine if the
// server page is displayed (if the size of the returned page is greater than
// the threshold) or if an internal error page is shown (if the returned page
// is smaller than the threshold).
//
```

IE6's Privacy slider was doing more than choosing whether to accept cookies. It read a compact P3P statement in a site's HTTP headers about what the site said it did with the data, and compared it with the rules for the level you picked. The default Medium setting is two long strings of boolean expressions in `inetcore/wininet/http/cookiepolicy.cxx`, one for the site you're visiting and one for sites embedded in it. Alongside accept and reject, the cookie code has two decisions called "leash" and "downgrade".

```cpp
// "leash" means that the cookie will only be used in 1st party context
if (pState->dwPolicyState==COOKIE_STATE_LEASH)
    dwImpliedFlags |= INTERNET_COOKIE_IS_RESTRICTED;

// "downgrade" option forces cookies to session
if (pState->dwPolicyState==COOKIE_STATE_DOWNGRADE)
    dwImpliedFlags |= INTERNET_COOKIE_IS_SESSION;
```

A leashed cookie can be sent when you visit the site that set it, but not when that site is embedded in somebody else's page. A downgraded cookie becomes a session cookie, so it is no longer saved for later browser sessions. [Microsoft's flag definitions](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/platform-apis/ms537340(v=vs.85)) spell out those storage and sending rules. Windows was trying to have the browser read privacy policies for you. It could control when a cookie was sent and how long it survived. The promises about what the server did with the information were still the server's promises.

The `AlphaImageLoader` filter exists, its header says, for "web pages that would like to display images that contain per pixel alpha", because ordinary PNGs went through a path that offered the decoder no surface with an alpha channel. The filter can stretch or crop an image but has only a TODO for tiling one, which is why you couldn't use it for a repeating background. CSS `expression()` values were handed to "the Trident recalc engine", which tracks dependencies between properties like a spreadsheet and always runs them as JavaScript. IE's conditional comments have an evaluator whose overview still shows an older syntax that could test the Java VM's version. A feature for client-side includes was never switched on.

```text
// To enable client-side <![include "http://www.foo.com/foo.htm"]> feature,
// uncomment the following line

// Not enabled for IE 5.0 - no time to test it
// #define CLIENT_SIDE_INCLUDE_FEATURE
```

On XP Professional you could be on the server end of the request as well. IIS 5.1 used Denali for Active Server Pages. There's a version each for XP and .NET Server in `inetsrv/iis/svcs/cmp`. The compiler replaces the literal HTML between pieces of script with numbered `Response.WriteBlock` calls. It recognises VBScript and three names for JavaScript, JScript, JavaScript and LiveScript, the name Netscape used before December 1995. Somebody left a 1996 “Microsoft ActiveX Server” credits page beside it, a list of numbers XOR-encoded using “Denali rocks!”. A marquee brings in the Denali Team, 129 people get thanks including Bill Gates, and Satchel Paige gets the last word about looking back. The build makes no mention of that page. The actual localhost page styles the product “Windows XP Server Internet Services”, presumably from before the rename. It also contains a rather optimistic comment about its JavaScript running before the ASP that generated it.

Of the ASP applications I like Internet Printing best. You could read a shared printer's queue at the server's printers site. When the manufacturer supplied no status page, Windows asked the printer for its front-panel display over SNMP, using VBScript at the server. Each character went into a table cell against a grey background. The person trying to follow this in the code has the added pleasure of `strBgnCol` opening a row and `strBgnRow` opening a cell.

```fallback
For i = 1 To iRow
    srcIndex = 1
    j = 1
    While j <= iColumn
        c = Mid (strArray(i - 1), srcIndex, 1)

        If c = "" Then
           tmpArray(j) = "&nbsp;"
        Else
            if Asc(c) <= 32 Then
               tmpArray(j) = "&nbsp;"
            Else
                If strLang = "JP" Then
                    tmpArray(j) = OleCvt.ToUnicode (c, 932)
                Else
                    tmpArray(j) = c
                End If
            End If
        End If
        j = j + 1
        srcIndex = srcIndex + 1
    Wend

    strHTML = strHTML & strBgnCol
    For j = 1 To iColumn
        strHTML = strHTML & strBgnRow & tmpArray(j) & strEndRow
    Next
    strHTML = strHTML & strEndCol
Next
```

Certificate Services in the server editions made allowances for IE, Netscape with KEYGEN, and “Lynx or other minimal browser”. The challenge in the Netscape form reads “provePequalsNP”. On XP Professional the IIS query extension for the Indexing Service, `idq.dll`, used `.htx` templates to format search results. Code Red spread through that component in July 2001, a month before XP was finished. Microsoft's bulletin MS01-033 dates the XP fix to Release Candidate 1. This tree already has the fix.

The Indexing Service has a longer history than its web interface. It carries a piece of Cairo, Microsoft's early-1990s attempt to make documents searchable by their contents and properties as part of a much more ambitious operating-system design. The search engine was meant to live inside OFS, Cairo's proposed filesystem. There's a trace of the move out of it in svccatpx.hxx, the client-side proxy for the service catalog.

```cpp
//  File:       svccatpx.hxx
//
//  Contents:   client-side proxy to SVC catalog.
//
//  History:    28-Feb-1994     KyleP   Created
//              16-Sep-1996     dlee    ported from ofs to cisvc
```

Bartosz Milewski, who led the content-index work, [wrote in December 2000](https://jacobfilipp.com/DrDobbs/articles/DDJ/2000/0012/0012c/0012c.htm) that his team had maintained two versions, the official one tied to OFS in the kernel, and another that ran in user mode against ordinary filesystems. He credits that second branch with letting the index survive OFS's cancellation. They had also used it to index NT's source code, making it valuable to developers who needed to find definitions and uses of functions. The component found a home in IIS, then Windows 2000. Microsoft's [June 1996 announcement](https://news.microsoft.com/source/1996/06/13/microsoft-adds-more-intranet-power-to-windows-nt-server-4-0/) still explicitly sold the search technology, code-named Tripoli, as an element of Cairo.

The header here is part of the live implementation. Asking the Indexing Service administration code to merge an index leads through `ForceMasterMerge` to the `CSvcCatProxy` class in that header, and the library is linked into `Query.dll`. The history says KyleP created the file on 28 February 1994 and dlee moved it from OFS to `cisvc` on 16 September 1996. A component designed to make a new kind of filesystem useful survived by becoming independent of that filesystem.

XP's web services had a server side too, and some of it is here. When XP didn't know what program opened a file, it offered to "Use the Web service to find the appropriate program". The site that answered is in `shell/tools/fileassoc` (its notes begin "This project manages [http://shell.windows.com/](http://shell.windows.com/)"), written in server-side JScript with an XML file per extension. It recommended RealPlayer, Winamp and CorelDRAW as readily as Microsoft's programs. The notes give the figures from the logs. PDF is far ahead with 231 requests (15.5660%), followed by the RealAudio playlist extension .ram with 137 (9.2318%), .rar with 89 (5.9973%), RealMedia .rm files with 78 (5.2561%), and .diz, the plain-text description inside a ZIP archive, with 37 (2.4933%).

```text
Count    Percent   Extension
=======  =======   =========
    231  15.5660   pdf
    137  9.2318   ram           RAM Meta file (RealAudio)  (PlayList)
     89  5.9973   rar           www.winrar.com  (***)
     78  5.2561   rm            RealMedia Files
     37  2.4933   diz           ZIP Archive Product Description file (http://www.a-direct.com/fileid.html) (Use notepad, because always plain ascii)  (***)
     ------------------ 38.53%
```

A version that would have looked the extension up in the background was switched off, an engineer explains, because they didn't want "to automatically submit the file extension of the user's file to the server without first asking for permission for personal privacy reasons". The Web Publishing and Online Print Ordering wizards work the other way round. The middle of the wizard is the provider's web page inside a native frame, the wizard's Next and Back buttons just call functions on that page, and the list of providers (MSN, Xdrive, Fujifilm, Kodak) was itself downloaded from `shell.windows.com`. Counting the Microsoft addresses hard-coded as strings into XP's code, I get about 280 across 24 hosts, and 161 of them go to redirectors (`redir.dll` and `go.microsoft.com/fwlink`) rather than to pages, presumably so Microsoft could move a page without patching Windows. Only one of the addresses I counted uses HTTPS, the activation address for Terminal Services licensing.

## Compatibility aka lies

What I had in mind by calling it XP so far is really two somewhat different things. People who used Windows 2000 already knew the NT kernel and had good reason to worry about their games. For people coming from 95 or 98, XP was supposed to give them that kernel and still run all the stuff they had accumulated in the nineties. How? Well, look up `windows/appcompat/db/dbu.xml`. Seven megabytes of UTF-16, 1,988 programs from over 600 vendors, and instructions for Windows about what to do for each. There are 374 shims that get in between a program and a Windows function. There are twelve ready-made combinations of them (one is what you select by asking to run something in Windows 95 compatibility mode). Then there are 33 patches that actually change instructions in the running program. The busiest shim is hardly any code at all in principle. When asked which Windows it is, `Win95VersionLie` says 95. It's against 471 executables.

```xml
<SHIM NAME="Win95VersionLie" FILE="AcLayers.DLL" PURPOSE="GENERAL" ID="{D6C32382-0ABD-4BD2-AB9F-871F87EF0B6E}">
    <DESCRIPTION>
        Hooks the GetVersion and GetVersionEx APIs so that they return
        Windows 95 version credentials. Applications often check to
        ensure that they are running on a Win9x system, even though
        they will run OK on an NT based system.
    </DESCRIPTION>
```

=EmulateHeap= is a funny name for it. `HEAP.C` says “Origin: Chicago”, and the thing in the XP compatibility library is the Windows 95 heap manager itself. That explains those 23 HEAPCHANGE entries under one engineer's name on 9 December 2000. Grim Fandango, M1 Tank Platoon II, BattleZone and others had been getting individual fixes for using freed memory, running past allocations or expecting a resized block to stay put. Give them back the allocator whose habits they'd depended on and the same fix does for the lot. Quicken 2001 went straight on that list (“An already released heap address was being accessed”). Joel Spolsky [heard from a SimCity developer](https://www.joelonsoftware.com/2004/06/13/how-microsoft-lost-the-api-war/) about Windows changing the allocator for SimCity to let the game use freed memory. Just look how many such favours one engineer could do in a day by XP.

```xml
<PATCH NAME="RollerCoasterTycoon" ID="{AF2E1116-4D63-4912-B0A3-5537434E8583}">
    <DESCRIPTION>
        - This fixes the ORIGINAL rollercoaster tycoon (right off the cd) without
          expansion packs (version 1.08.164).
        - Removes the size overrides to prevent stack misalignment due to word push and
          pop instructions.
        - Jump around the IDirectDraw::Release to prevent an Access Violation on exit.
    </DESCRIPTION>
    <MATCH_BYTES MODULE="%EXE%" OFFSET="0x00026F40">66 ff 35 68</MATCH_BYTES>
    <WRITE_BYTES MODULE="%EXE%" OFFSET="0x00026F40">90 ff 35 68</WRITE_BYTES>
    <MATCH_BYTES MODULE="%EXE%" OFFSET="0x00026F4E">66 8f 05 68</MATCH_BYTES>
    <WRITE_BYTES MODULE="%EXE%" OFFSET="0x00026F4E">90 8f 05 68</WRITE_BYTES>
```

XP kept three copies of that patch for three builds of `rct.exe`, telling them apart by file size and checksum. A neighbouring file called `Tracks\Batflyer.TD4` helped identify the game. Final Fantasy VII's movies played upside down. Its fix disabled the `UYVY` and `YUY2` video formats in the TrueMotion codec. Golden Nugget had 43 bytes of instructions made inert. Its entry ends with "What were they thinking?"

```text
DominantSpecies contains an invalid check code that looks like the following:

    mov  esi,A
    mov  eax,B
    sub  eax,esi
    cmp  eax,ebp
    jle  @@Loc
    mov  eax,ebp
@@Loc:

In a particular case: B=-1 and A<0x80000000 this jump will be incorrectly
taken. The reason this works on Win9x is that A>0x80000000 because it's a
memory mapped file. On NT, no user mode address can normally be >2GB.

This shim patches the app with a 'cli' instruction so that it can perform
some logic when the exception gets hit. This is admittedly slow.
```

NT also had a more general idea of compatibility. The same kernel could present itself to a program as one of several quite different operating systems, and one of those personalities was a little Unix environment implementing POSIX. If you're familiar with Unix, have a look at `ttyname`. You give it a file descriptor and it should tell you the name of the terminal the descriptor refers to.

```c
char *
__cdecl
ttyname(int fildes)
{
    static char s[7];
    s[0] = 0;
    return NULL;
}
```

Give ttyname any descriptor you like and you get `NULL`. There's a contemporary account of why that mattered. Stephen Walli, then at Softway Systems working on a fuller Unix environment, picked this very function for his [1997 USENIX paper](https://www.usenix.org/legacy/publications/library/proceedings/usenix-nt97/full_papers/walli/walli.pdf). The standard permitted `NULL` if the system couldn't determine the terminal's name. This implementation was in the position of never being able to determine it. For a federal purchase that specified these interfaces, [FIPS 151-2](https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub151-2-1993.pdf) required POSIX conformance. Walli could see how the purchasing requirement had been met. Someone trying to find out which terminal they had open still had a problem.

Turn from ttyname to `forksup.c` in the memory manager and you get some idea of the work Microsoft did put into Unix. Calling `fork` gives the child what looks like a copy of its parent's address space. For a page that both processes only read, one physical copy will do. The memory manager has to give them separate copies when one writes to the page.

```text
This routine stands on its head to produce a copy of the specified
process's address space in the process to initialize.  This
is done by examining each virtual address descriptor's inherit
attributes.  If the pages described by the VAD should be inherited,
each PTE is examined and copied into the new address space.

For private pages, fork prototype PTEs are constructed and the pages
become shared, copy-on-write, between the two processes.
```

Softway's Unix was Interix. Microsoft acquired it when it [bought Softway's assets in September 1999](https://news.microsoft.com/source/1999/09/17/microsoft-acquires-softway-systems-to-strengthen-future-customer-interoperability-solutions/). Even the announcement encouraged customers eventually to move their programs to Win32. By the time XP went on sale the [original POSIX subsystem was gone from the product](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2004/ms04-020). Its source is here, though, and the memory manager still includes forksup.c in the build. You can follow the federal requirement into the first implementation, the acquisition of a more useful one, and the survival of some of the work after the first one went away.

Dan Lovinger put a small cache into NTFS in August 1995 for programs that expected the file system to “hold onto” information about a file even after its directory entry had gone. Take an editor saving yesterday's document. It writes a temporary file and replaces the old one with it. The new file can pick up the old creation date and DOS short name if it appears soon enough, under the same name in the same directory. This also works after a rename. NTFS calls it tunneling. Looking in that cache for yesterday's document would be a disappointment. All it kept was the metadata.

```c
//    Information is retained in the tunnel cache for a fixed period of time.  MarkZ would
//    assume that a value of 10 seconds would satisfy the vast majority of situations.  This
//    could be controlled by the registry or could be a compilation constant.
//
//  Change: W95 times out at 15 seconds. Would be a registry value initialized at tunnel
//  creation time, with a proposed default of 15 seconds.
```

There are 256 entries on a workstation volume with the defaults. The original proposal gave it ten seconds. Further on someone records what 95 did, and the fifteen comes from there. On a create, NTFS looks for that remembered name before it sets the file's creation time. A fresh date means it didn't find tunneled data. You can lose an entry before the fifteen seconds are out, you can set other limits in the registry, and a case-sensitive POSIX open doesn't look in that cache at all.

## Kernel32 hack for a children's game

```c
// Sure, we could have checked this on a compat bit instead, but the ISV is the
// Children's Television Workshop people and if they do this silliness in any
// of their other apps, we'll get those fixed "for free".
if ( 0 == lstrcmpi( lpszDll16, (LPCSTR)"mem16.dll" ) &&
     0 == lstrcmpi( lpszThunkFunc, (LPCSTR)"GetMemory" ) )
{
    //
    // Elmo's Preschool Deluxe calls to a 16bit dll they ship just
    // to get physical and virtual mem.  Let's give 'em a pointer to our routine that
    // will give it numbers that makes it happy.
    //
    *ppfnThunk32Func = ReturnMem16Data;
   return(TRUE);
}

// Stub this function for King's Quest and Bodyworks 5.0 and other random Win 95 apps.
```

```c
//  Also refuse to free blocks that are not eight-byte aligned.
//  The specific mistake in this case is Office95, which likes
//  to free a random pointer when you start Word95 from a desktop
//  shortcut.
//
//  As further insurance against mistakes, check the segment index
//  to make sure it is less than HEAP_MAXIMUM_SEGMENTS (16). This
//  should fix all the dorks who have ASCII or Unicode where the
//  heap header is supposed to be.
```

```c
// Crappy hack for Sage, which passes unitialized memory to SetWindowPlacement.
// They used to get lucky and get zeros for the max position, but now they end
// up with non-zero stack trash that causes bad things to happen when sage is
// maximized.  Thus, zero a bunch of stack to save their tail...
void ZeroSomeStackForSage()
{
    BYTE aByte[1024];

    memset(aByte, 0, sizeof(aByte));

    aByte;
}
```

```cpp
#define OACF_CORELTRASHMEM  0x10000000  // CorelDraw relies on the fact that
                                        // OLE16 trashed memory during paste-
                                        // link.  Therefore, we'll go ahead
                                        // and trash it for them if this
                                        // flag is on.
```

```cpp
BOOL OutLook98HackReqd(CMarkup * pMarkup, ULONG uLine, ULONG uCol)
{
    if (((36 == uLine) && (35 == uCol) ||
         (51 == uLine) && (28 == uCol)) &&
        !_tcsicmp( (TCHAR *)CMarkup::GetUrl(pMarkup), _T("outday://")))
        return TRUE;
```

```cpp
//  We return no attributes (specifically, Hijaak looks for
//  SFGAO_FILESYSTEM) and Hijaak will say, "Whoa, I don't know
//  how to patch this guy; I'll leave it alone."

STDAPI FakeHijaak_GetAttributesOf(void *_this, UINT cidl, LPCITEMIDLIST *apidl, ULONG *rgfInOut)
{
    *rgfInOut = 0; // Move along, nothing to see here
    return S_OK;
}
```

```text
WinBench 97 uses 300x150 size bitmaps for its pause box.  The pause box is
showed when WinBench 97 has disabled timing and is loading more playback
data from the hard disk.  So here we have a way to do some stuff when which
will not be timed.  What we will do is allocate enough heap memory for 8
full-screen device bitmaps.  This will make the PowerPoint test very happy
since it is allocating these 8 full-screen device bitmaps during the slide
show.  The only drawback is that NT will swap memory to hard disk in the
background.  This will lower the Access score which we don't want.  That is
why we have added a counter.  The Access test uses 10 300x150 bitmaps so we
count down until Access has passed.  Then we will start pre-allocating heap
space during each 300x150 bitmap request.

But this will drop the CorelDRAW test a little which *will* show up in the
overall score.  So one extra allocation is requested.  We will pre-allocate
the heap memory during every full-screen device bitmap (see SWAT2) when the
count down counter has reached zero.
```

One of the GDI printer classes is dated 1991. Somebody called a variable in it `ptlPrinterHackDiesAfterTheBeta`. Here it is in the XP tree, ten years down the road.

## Minesweeper's hundred-slot queue

Minesweeper ("by Robert Donner and Curt Johnson", and in its file header "WinMine (a.k.a. Mines, BombSquad, MineSweeper…)") has the best find in this article, but the well-known stuff first.

The [xyzzy cheat](https://minesweepergame.com/history/xyzzy.php) is defined in the code, and named after the magic word in Colossal Cave Adventure. Type X, Y, Z, Z, Y, hold Ctrl, and the top-left pixel of your screen turns black when the mouse is over a mine and white when it isn't. The pixel is set from the mouse-move handler in `winmine.c`.

```c
//
// This is the cheat:
// If you hold down the shift key and type 'XYZZY'
// then when you hold down the control key, to upper
// left hand corner pixel will show the state of the
// mine field under the mouse.  Oh. joy.  I can win.
//
else if (iXYZZY != 0)
    if (((iXYZZY == cchXYZZY) && (wParam & MK_CONTROL))
       ||(iXYZZY > cchXYZZY))
    {
    xCur = xBoxFromXpos(LOWORD(lParam));
    yCur = yBoxFromYpos(HIWORD(lParam));
    if (fInRange(xCur, yCur))
        {
        HDC hDC = GetDC(NULL);
        SetPixel(hDC, 0, 0, fISBOMB(xCur, yCur) ? 0L : 0x00FFFFFFL);
        ReleaseDC(NULL, hDC);
        }
    }
```

```c
#ifdef XYZZY
        case VK_SHIFT:
            if (iXYZZY >= cchXYZZY)
                iXYZZY ^= 20;
            break;

        default:
            if (iXYZZY < cchXYZZY)
                iXYZZY = (szXYZZY[iXYZZY] == (TCHAR) wParam) ? iXYZZY+1 : 0;
            break;
```

The definitions at the top of the file sit inside `#ifndef DEBUG`, as if the cheat were meant to stay out of some builds, but NT's build system calls its debug flag `DBG`, so every NT build of Minesweeper has the cheat compiled in.

The thing I found more interesting was in `shell/osshell/ep/winmine/rtns.c`. If you click a blank, the game opens the squares around it and it has to do the same for any of those that turn out to be blank. This is just a breadth-first flood fill. `StepXY` is the part that actually opens a square and puts it in the queue if the number of mines next to it is zero. In `StepBox` the entire working queue is an array of a hundred places (iStepMax), used as a ring so writing the next one after the last brings you back to position 0.

```c
        if (cBombs != 0)
                return;

        rgStepX[iStepMac] = x;
        rgStepY[iStepMac] = y;

        if (++iStepMac == iStepMax)
                iStepMac = 0;
}
```

```c
VOID StepBox(INT x, INT y)
{
        INT iStepCur = 0;

        iStepMac = 1;

        StepXY(x,y);

        if (++iStepCur != iStepMac)

                while (iStepCur != iStepMac)
                        {
                        x = rgStepX[iStepCur];
                        y = rgStepY[iStepCur];

                        StepXY(x-1, --y);
                        StepXY(x,   y);
                        StepXY(x+1, y);

                        StepXY(x-1, ++y);
                        StepXY(x+1, y);

                        StepXY(x-1, ++y);
                        StepXY(x,   y);
                        StepXY(x+1, y);

                        if (++iStepCur == iStepMax)
                                iStepCur = 0;
                        }
```

## The boot screen is a black picture

The first thing XP showed you was a black screen with the Windows flag, "Microsoft Windows XP Professional" (or Home Edition), and under it a thin rounded track. The three squares crawling through it were blue on Professional and green on Home Edition in this tree. They didn't measure anything. They looped for as long as it took to reach the logon screen.

The obvious place to look for that picture is the kernel's `base/ntos/init/boot.bmp`. It's the right size, 640 by 480 in sixteen colours, run-length compressed to 14 kilobytes. Open it and there's absolutely nothing to see. Whoever made the bitmap set all sixteen colours to black. Twelve of the nineteen bitmaps in the kernel's resource script are like that. The colours you remember are in `MainPalette` in `base/ntos/init/anim.c`, which the header dates to August 2000 and attributes to Peter Alschitz.

```c
RGBQUAD MainPalette [FULL_PALETTE_SIZE] = { {0,0,0,0}, {21,26,32,0}, {70,70,70,0}, {210,62,45,0},
                                            {1,101,83,0}, {5,53,178,0}, {126,126,126,0}, {0,146,137,0},
                                            {252,127,94,0}, {32,107,247,0}, {255,166,141,0}, {4,220,142,0},
                                            {27,188,243,0}, {188,188,188,0}, {252,252,252,0}, {255,255,255,0} };
```

You might expect the fade to end on the colours somebody picked for the logo. It falls one step short, and you can work out just how bright XP got from the order of two operations in the thread.

```c
case PLT_START:
    FadePalette ((UCHAR)(PaletteNum));
    FadePaletteColor (0, COLOR_FADE_TEXT); // #1 - color of fading text
    if ((++PaletteNum)>=FADE_GRADES) {
        PltRotBarStatus = PLT_CYCLE;
        FadingIn = TRUE;
        PaletteNum = 1;
    }
    break;
```

=FadePalette= multiplies each colour by `PaletteNum` and divides by `FADE_GRADES`, which is 20. When PaletteNum reaches 20 the thread has already finished applying colours and switches to moving the squares. So the biggest multiplier the screen actually got was 19/20. The brightest white was 242, or 60 out of 63 by the time it went into the VGA's six-bit colour registers. People watched that logo come up at 95% brightness for about a decade. I doubt anybody noticed. The demo reads the real `boot.bmp` and puts it through the same fade.

```c
InbvBitBlt(Bitmap, 0, 0);
//if (SharedUserData->NtProductType == NtProductServer) {
if (SharedUserData->NtProductType != NtProductWinNt) {
    // make some fixes for server bitmap: remove "XP"
    UCHAR sav_copyright[64];
    InbvScreenToBufferBlt(sav_copyright, 413, 237, 7, 7, 8);
    InbvSolidColorFill(418,230,454,256,0);
    InbvBufferToScreenBlt(sav_copyright, 413, 237, 7, 7, 8);
```

It copies the small registered-trademark sign after "Windows" into a buffer (called `sav_copyright`, although it's an R in a circle), paints a black rectangle over the letters XP, puts the sign back, and then the kernel stamps a small ".net" bitmap on top. The Server button in the blog demo does the same, in the same order and at the same coordinates.

The squares don't measure the work, but the kernel does remember some of it. XP's cache manager records the memory pages used during boot, then reads them ahead of time on later boots, grouping reads that would otherwise send the disk head back and forth. The boot prefetcher, `base/ntos/cache/prefboot.c`, by Cenk Ergan in March 2000, has a particularly nice trick. It measures how long the video driver takes to initialise and saves that time in the registry. Next boot, while the video driver is busy, it reads pages that later parts of startup will need. Its budget is the previous delay, rounded down to whole seconds, multiplied by a configurable number of pages per second.

```c
//
// Determine how many pages max we can prefetch in parallel to video
// initialization.
//

VideoInitMaxPages = (VideoInitTime / 1000) * VideoInitPagesPerSecond;

//
// We can only prefetch pages used after winlogon in parallel to video
// initialization. Determine exactly how many pages we will prefetch
// starting from the last boot phase.
```

The default is 1,500 pages per second, and it only uses this opportunity for pages needed after Winlogon starts. If there is no valid previous timing, this part of the budget is zero. The window system really calls the prefetcher immediately before and after `InitVideo`, so this is wired into normal startup. The logo's animation and the disk's activity are doing separate jobs. Behind the looping squares, Windows is using one piece of waiting to hide another. Mark Russinovich and David Solomon's [2001 account of XP's kernel](https://learn.microsoft.com/en-us/archive/msdn-magazine/2001/december/windows-xp-kernel-improvements-create-a-more-robust-powerful-and-scalable-os) explains the wider prefetch design.

## How the Start menu picks its six programs

XP's Start menu has your browser and your mail client pinned at the top of the left column, and six programs you "use frequently" under them. I'd always assumed that list counted launches. It's a score, and the score decays when you stop using a program.

The engine is called UserAssist and lives in `shell/browseui/emclient`. Its design note (`shell/docs/uassist.txt`, February 1998, from the Internet Explorer 5 days) counts time in sessions, which are roughly days. A new session starts when you open the Turn Off Computer dialog long enough after the last one, or after twelve hours with no keyboard or mouse input. "Long enough" is meant to be twelve hours and comes out at about ten and three quarters, because UserAssist's clock ticks in 53.7-second units that it treats as minutes. As `uacount.h` puts it, "currently we just assume a UATIME is exactly 1 minute, which it's not… easy enough to do, but we'll wait until i have time to do the math." Every time Explorer reads a program's score it first decays it by the number of sessions since it was last used, through a table in `uacount.cpp` marked "from mso-9 spec". MSO-9 is Office 9, better known as Office 2000, whose personalised menus hid the items you hadn't clicked lately. A few sessions without a program cost it a point, the losses grow from there, and thirty-one sessions after you last used it the score is gone. Its first row gives the thresholds in sessions, 3, 6, 9, 12, 17, 23, 29 and 31.

```cpp
// from mso-9 spec
// last used 'timTab' sessions ago => dec by >-of abs, pct
// n.b. this table is non-cumulative
static const int timTab[] = { 3, 6, 9, 12, 17, 23, 29,  31,  -1, };
static const int absTab[] = { 1, 1, 1,  2,  3,  4,  5,   0,   0, };
static const int pctTab[] = { 0, 0, 0, 25, 25, 50, 75, 100, 100, };
```

```c
// 981029 new incr algorithm per ie5 PM
// UAC_MINCOUNT: initial inc starts at 6
// _fNoDecay: but, UAssist2 doesn't do this
if (_cCnt < UAC_MINCOUNT && !_fNoDecay)
    _cCnt = UAC_MINCOUNT;
```

The header that defines that six files it under "tunable values for IncCount (talk to your neighborhood PM)", which I love.

There's a fairly practical reason to care about the six. People examining a seized machine used the UserAssist entries in the registry to tell what had run on it. XP-era guides said the [raw count started at five instead of zero](https://www.4n6k.com/2013/05/userassist-forensics-timelines.html), so you ought to subtract five. RegRipper, widely used for this work, subtracts five whenever the stored value is greater than five. It works beautifully for a first launch. Suppose you launched a program fifty times, then went 31 UserAssist sessions without using it before opening it again. The same calculation gives you one launch. As for the value names, the “encryption” is ROT13, with a comment about someday needing an international-aware scheme. Someday never came.

```cpp
// ASsert that the slots are evenly shared between MSFT and the OEM
COMPILETIME_ASSERT(ARRAYSIZE(rgpidlMFU) % 2 == 0);

// The OEM can provide up to four apps, and we will put as many
// as fit into into bottom half.
{
    MFUEnumerator mfuOEM;
    for (iSlot = ARRAYSIZE(rgpidlMFU)/2; iSlot < ARRAYSIZE(rgpidlMFU); iSlot++)
    {
        rgpidlMFU[iSlot] = mfuOEM.Next(&mex, TEXT("OEM%d"), 4, FALSE);
    }
}
```

## FreeCell's game numbers

FreeCell was Jim Horne's. His history line puts the first code in June 1991 and the Win32 port in October. If the title says “FreeCell Game #11982”, 11982 is the number that went into the C runtime's random generator. In `ShuffleDeck` in `shell/osshell/ep/freecell/display.c` the cards start out numbered zero to 51. Take `rand()` modulo the number left, give that card to the next column and fill its place with the last card still in the deck. Do this fifty-two times. Even `rand()` is here in `base/crts/crtw32/misc/rand.c`, a multiply and an add. The comment on `srand()` credits the BASIC random number generator. Anybody using that same generator and deal number could reproduce the game.

My favourite comment in the leak is just above that shuffle. A game developer coming along later might quite reasonably think of improving it. The warning was to expect “the wrath of people who have invested a huge amount of time solving these games”. The shuffle algorithm was already public, so players could refer to a game by its number.

```c
//
// Caution:
//      This shuffle algorithm has been published to people all around. The intention
//      was to let people track the games by game numbers. So far all the games between
//      1 and 32767 except one have been proved to have a winning solution. Do not change
//      the shuffling algorithm else you will incur the wrath of people who have invested
//      a huge amount of time solving these games.
//

//      The game number can now be upto a million as the srand takes an integer but the
//      the random value generated by rand() is only from 0 to 32767.
//

srand(gamenumber);
for (i = 0; i < 52; i++)
{
    j = rand() % wLeft;
    wLeft --;
    card[(i%8)+1][i/8] = deck[j];
    deck[j] = deck[wLeft];
}
```

```c
UINT GenerateRandomGameNum()
{
    UINT wGameNum;

    srand((unsigned int)time(NULL));
    rand();
    rand();
    wGameNum = rand();
    while (wGameNum < 1 || wGameNum > MAXGAMENUMBER)
        wGameNum = rand();
    return wGameNum;
}
```

F2 deals from 1 to 32,767. The test against a `MAXGAMENUMBER` of one million never enters into it, so to see the remaining 967,233 deals you have to type a number into Select Game. Beneath the ordinary range are two more, -1 and -2. Someone laid those out by hand. According to Keller the joke goes back to Windows 95, and the dialog calls negative numbers special cases for unwinnable shuffles. In -1 the columns are each a single suit and the aces are buried under the odd cards. In -2 each ace is underneath its King, Queen, Jack, Ten, Nine and Eight at the bottom of a column.

Solitaire repeats too, only it doesn't show you the numbers. In `shell/osshell/games/sol/sol.c` it seeds each deal with the Unix time modulo 32,768. That's 32,768 deals recurring every 9 hours, 6 minutes and 8 seconds. Two XP computers with the right time would deal the same cards if you started in the same second. The comment there is about a report that the games never changed, which the people working on it hadn't been able to reproduce.

```c
// It was reported that games never changed.
// We could not repro it so see if it happens
// and output a message to the debugger.
//

Param= (INT) time(NULL);
srand( igmCur = ((WORD) Param) & 0x7fff);
```

Back in FreeCell, Ctrl+Shift+F10 opens a “User-Friendly User Interface”. The note says the strings needn't be translated. “Choose Abort to Win, Retry to Lose, or Ignore to Cancel.” The interesting part about Abort is that you still have to make a move. The next time the normal tidy-up asks `Useless()` whether a card can go home, it gets yes for everything. Off go the cards in the wrong order but with their usual graceful glide. Without the cheat, aces and twos can go straight home. For a higher card both opposite-colour cards one rank below it must already be there, so nobody on the table will need that card to play on.

## Internet Explorer could justify Arabic

A few months ago I wrote about [how much trouble the web still has with Arabic typography](https://lr0.org/blog/p/arabic/#e8u7vsh0xyk0), and the heart of that article was a missing feature. Arabic can be justified by elongating the strokes inside words, the kashida. Browsers stretch the spaces between words, so you get rivers. I said there that [Internet Explorer 5.5 implemented](https://learn.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/platform-apis/aa704188(v=vs.85)) `text-justify: kashida` in 2000, and that the value was later dropped from the CSS drafts because nobody else implemented it. What I didn't say is how IE decided where to stretch, and that code is in this tree.

IE does it in two steps. Trident, IE's layout engine, asks Uniscribe (the part of Windows that shapes complex scripts) what kind of justification point each glyph is, and Uniscribe answers with one of the Arabic classes listed in `usp10.h`. Then `inetcore/mshtml/src/site/text/linesrv.cxx` ranks those using another table and picks the best available place in each word to stretch, with ties going to the later letter. Uniscribe's letter table isn't in the tree, but Microsoft published the rules for IE 5.5 at the time, and Edo Smitshuijzen of the Khatt Foundation [reproduces them](https://www.khtt.net/en/page/1821/the-big-kashida-secret).

1. First comes the place after a tatweel already in the text,
2. then after an initial or medial seen or sad (س ش ص ض),
3. then before a final heh, teh marbuta or dal (ه ة د).
4. Fourth comes the place before a final alef, tah, lam, kaf or gaf (ا ط ل ك گ).
5. Fifth is before a medial ba-like letter that joins a final ra, ya or alef maqsura, so the join itself isn't stretched.
6. Sixth is before a final ra, waw, ain, qaf or fa (ر و ع ق ف),
7. and seventh before any other connected letter.
8. IE adds one rank at the bottom that the published list doesn't have, before a medial ba-like letter (ب ت ث ن ي).

If you've ever watched a calligrapher stretch a line, the top of that list looks familiar. The long stroke after an initial seen, and the pull before a final heh or alef, are where they usually stretch. The chosen place gets the first priority in the line layout (LineServices, also in the tree, under `windows/richedit/lssrc`) and the spaces get the second, so the slack in every justified line goes to kashidas first and only what's left goes to the spaces. In `linesrv.cxx` that's `prior = 1` for the chosen letter (`iBestPr`) and `prior = 2` for the space (`iPropL`), in a branch that only runs while the kashida share is exactly 100, which is what it is when nobody has set it.

```cpp
case styleTextJustifyNotSet:
case styleTextJustifyKashida:
case styleTextJustifyAuto:
    if (flKashidaPct == 100)
    {
        if (iBestPr >= 0)
        {
            rgExpType[iBestPr] = exptAddInkContinuous;
            rgexpinfo[iBestPr].prior = 1;
            rgexpinfo[iBestPr].duMax = lsexpinfInfinity;
            rgexpinfo[iBestPr].fCanBeUsedForResidual = FALSE;
            rgexpinfo[iBestPr].u.AddInkContinuous.duMin = iKashidaWidth;
        }

        rgExpType[iPropL] = exptAddInkContinuous;
        rgexpinfo[iPropL].prior = 2;
        rgexpinfo[iPropL].duMax = lsexpinfInfinity;
        rgexpinfo[iPropL].fCanBeUsedForResidual = TRUE;
        rgexpinfo[iPropL].u.AddInkContinuous.duMin = 1;
    }
```

One IE-only value and two IE-only properties steer it. The value is `text-justify: kashida`, which is also what the default did, so justified Arabic in IE was elongated without anybody asking. The property `text-kashida-space` sets the share of the slack that goes to elongation instead of spaces. The other, `text-kashida`, breaks every line a little short on purpose so there's always something to elongate. As far as I can tell, `text-kashida-space` never worked as intended. CSS percentages are stored multiplied by a hundred, and `linesrv.cxx` reads the raw number.

```cpp
if (!plsrun->_pPF->_cuvTextKashidaSpace.IsNull())
{
    flKashidaPct = plsrun->_pPF->_cuvTextKashidaSpace.GetUnitValue();
}

if (flKashidaPct == 0)
{
    iWhiteWidth = iKashidaWidth;
    iKashidaWidth = 1;
}
else if (flKashidaPct < 100)
{
    iWhiteWidth = max((int)((float)iKashidaWidth * ((100 - flKashidaPct) / flKashidaPct)), 1);
}
```

The blog demo justifies the paragraph that opened that article both ways, and has a switch that makes `text-kashida-space` work the way it was presumably meant to. My hand-set mockup there put the elongations where I thought they belonged, and IE's rules put them in the same place in 13 of the 17 words it justifies. In three of the four it disagrees with, IE goes for the stroke after a seen or sad, which the published rules rank above everything except a tatweel that is already there.

GDI had kashida code too, separate from IE's. Samer Arafeh wrote it for the complex-script language pack in March 1998, and it splices real tatweel glyphs into the text for programs that call `GetCharacterPlacement` with `GCP_KASHIDA`. XP's Arial and Times New Roman ship with OpenType justification tables listing kashida glyphs as short as an eighth of an em. So in 2001 Windows could elongate Arabic in GDI, in its fonts and in its browser, and the browser did it by default. Then IE lost, the kashida value was taken out of the CSS drafts, and the browsers I wrote about in my earlier article stretched the spaces. Last month a Chromium contributor filed an [Intent to Prototype](https://www.mail-archive.com/blink-dev@chromium.org/msg17112.html) for CSS kashida justification, proposing `text-justify: kashida` and `text-kashida-space` as "previously supported in Internet Explorer and EdgeHTML", so IE's design might be coming back twenty-five years later. I hope they read the percentage properly this time.

## How licensing worked

For a buyer of boxed Windows, the change in XP came after entering the twenty-five characters on the yellow sticker. That part was old. XP was the first Windows to ask a normal retail customer to activate the installed copy with Microsoft, by telephone or over the Internet, within thirty days. Microsoft had already tried it with Office in several countries. Its [announcement for Windows and Office worldwide](https://news.microsoft.com/source/2001/02/02/microsoft-anti-piracy-solutions-extended-to-upcoming-versions-of-office-windows-and-visio-products-worldwide/) came in February 2001, and the example it gave a friendly name to was “casual copying”, one disc passing around a household or workplace.

The part I wanted to read first is missing. Setup registers `licdll.dll` under the rather promising name “Windows Product Activation (WPA) Active X control”. You get its name, the names of a few other files, descriptions like “WPA license store” and “WPA balloon reminder”, and no source for the agent itself. On the other hand I could read pretty much every word Microsoft put in front of the customer, including what happened when the customer kept saying no. There's also an older licensing system for servers, considerably more of which survives.

The five boxes live on three different setup pages. Buy the box and Windows sends you to “the yellow sticker on the back of your Windows CD folder”. Buy a computer with Windows on it and the answer is on “the lower section of your Certificate of Authenticity”. At work you were supposed to find your “License Agreement Administrator”. The boxes themselves turn everything into capitals and switch off the East Asian input method. Keys entered there, supplied in an unattended setup file, or given to the first-run wizard all reach `pidgen.dll`. The description in the DLL is “Pid3.0 generation”.

```c
//
// eat spaces
//
if ((msg == WM_CHAR) && (wParam == VK_SPACE)) {
    return(0);
}

if ((msg == WM_CHAR)) {
    //
    // First override: if we have the max characters in the current edit
    // box, let's post the character to the next box and set focus to that
    // control.
    //
```

There's even code for what becomes of a stray sixth character. It gets posted to the next box, just as backspace in an empty box takes you back one. Somebody wrote the error message twice. “The CD Key you entered is not valid.” on a retail CD, and “The Product Id you entered is not valid.” on the other two.

There’s a build of `pidgen.dll` for each edition. They each carry two public keys as resources, one to recognise a product key issued for retail and one for a key issued through a PC maker. Setup could tell when the key belonged to a different edition.

```text
#ifdef BUILD_PRO
1       BINK    DISCARDABLE        "00044.pub"
2       BINK    DISCARDABLE        "00045.pub"
#endif

#ifdef BUILD_PER
1       BINK    DISCARDABLE        "00042.pub"
2       BINK    DISCARDABLE        "00043.pub"
#endif

#ifdef BUILD_TRIAL
1       BINK    DISCARDABLE        "00000.pub"
2       BINK    DISCARDABLE        "00001.pub"
#endif
```

`PRO` is Professional and `PER` is Personal, which is what the build called Home Edition. `TRIAL` was the pair the betas used. A Professional CD wouldn’t take a Home key or a retail installation an OEM one. The instruction to swap the beta pair for the final public keys at release is, I assume, why XP beta keys stopped working on the finished product. They left the server on the trial pair. The reason given was “we are not shipping SRV”. It was another year and a half before it shipped as Windows Server 2003.

What pidgen hands back is two things. One is the Product ID you could read on the General tab of System Properties. The other is a binary record that setup puts in the registry as `DigitalProductId`.

```cpp
wsprintfA(
    lpstrPid2,
    "%s-%03.3ld-%07.7ld-%s",
    lpstrRpc,
    (LONG)dwSeq1,
    (LONG)dwSeq2,
    szRand);
```

The number on the screen had five digits for the product, three and seven worked out from the key’s serial number, and five more. On a copy that came with a PC the group of three was replaced by OEM. You could tell where your Windows came from without leaving System Properties.

The binary record says more about how the copy was sold. Its header lists seven licence types.

```c
typedef enum {
    ltFPP,
    ltCCP,
    ltOEM,
    ltSelect,
    ltMLP,
    ltMOLP,
    ltMSDN
} LICENSETYPE;
```

FPP is the full packaged product, the box in the shop. CCP is the cheaper upgrade. The code calls the check “Compliance Checking”, since you had to own something to upgrade from. OEM was the computer maker’s copy. Select, MLP and MOLP were company licensing programmes (MOLP is Open License, if I’m reading the initials right), and MSDN was the developer subscription. An upgrade CD needed an upgrade key and a full CD a full key when you ran `winnt32` from inside the old Windows. The PC makers had upgrade discs that came with full keys, so their media got an exception the comment describes as “broken by design”. There’s another comment on trying a clean install with an upgrade. “Bad user, bad.”

```c
if (SourceInstallType != OEMInstall){
        // we want OEM FPP and CCP keys to be accepted by either media.  It seems like
        // there will be OEM CCP media, but only FPP keys, which is why we aren't
        // checking to make sure they match, as it's broken by design.
        if (UpgradeOnly != fStepUp){
            // user is trying to do a clean install with upgrade only media.  Bad user, bad.
            PidMatchesMedia = FALSE;
            return FALSE;
        }
}
```

About ninety lines up, `ValidatePidEx` hands pidgen a made-up SKU ending in XYZZY. According to the comment the SKU mattered to system setup and hardly at all to winnt32. That makes another appearance for Colossal Cave’s magic word, after Minesweeper.

Windows 2000’s volume media didn’t ask for a key at all. The superseded path is still in XP’s setup, commented out with a note about Select media. XP asked companies for a key too, which is why there’s a third version of the key page. [Microsoft’s deployment guide](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-xp/bb457096(v=technet.10)) says volume copies didn’t require activation. At the end of setup, Windows asks the licence agent whether this copy needs activating. On a volume installation it deletes both Activate Windows shortcuts.

Service Pack 1 was the first time I found setup turning particular leaked keys away. Microsoft said in August 2002 that SP1 wouldn’t install on copies using either of two widely circulated volume keys, as [The Register](https://www.theregister.com/2002/08/26/ms_to_intro_product_key/) reported at the time. There’s a short list of rejected keys in SP1’s pidgen. The release build also rejects the range issued for the service pack’s beta. SP1 acquired a new message which Microsoft later quoted in its support article on changing a volume licence key.

> “The Product Key used to install Windows is invalid.”

You were to go back to your administrator or the retailer for a valid one. If you suspected you'd been sold a pirated copy, the rest of the message invited you to write to Microsoft's Anti-Piracy Team and promised to keep whatever personal information you sent them in strict confidence.

```js
var L_LogMeOff_Text = "N<u>o</u>, log me off";

if (ndaysleft == "0")
{
    g.act_par01_ZeroDays.style.display = "inline";
    g.act_spn3.innerHTML = L_LogMeOff_Text;
    if (window.external.HasTablet())
    {
        g.act_par03_Tablet.style.display = "inline";
    }
}
```

The limit is written down in [TechNet](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-xp/bb457096(v=technet.10)). You got thirty days from installation, or sixty with an MSDN copy. When they ran out you couldn't log on interactively until you activated, though the services kept running on the machine. As for the balloons that spent the month reminding you, one program was called `wpabaln.exe` and all I've got of it is its name in the setup list. There's a second, `oobebaln.exe`, with its main file missing. Its messages are still there, down to the little “Click here to activate now…” and the name of the scheduled task, “Activation reminder”.

```text
MessageId=10001 SymbolicName=MSG_DAYS_LEFT
Language=English
%1!d! days left for activation.%0
.

MessageId=10002 SymbolicName=MSG_CLICK_TO_ACTIVATE
Language=English
Click here to activate now...%0
.

MessageId=10003 SymbolicName=MSG_CONTACT_ADMIN
Language=English
Please ask your administrator to activate this computer.%0
```

PC makers could ship Windows already activated on their machines, which Microsoft described as “locked to a machine's firmware (BIOS)”. In the tree there are four `oembios` files marked “WPA tie file”, a component description identifying them as System-Locked Preinstallation files and setup copying them into place. The SP1 Windows Update client also asked the licence DLL for an encrypted copy of the product ID. It put that in the description of the machine it sent to the update servers.

```cpp
//Note: Return value  is not checked because
//Any failure to get the PID is not considered as a failure on the GetSystemSpec method
//If the pid attribute is missing on the supported platforms  it is still considered as
//an invalid pid case and no items will be returned in the catalog from the server
//if there is any error bstrPID will  be null and it will not be added to
//the systemspec xml
```

The programmer’s comment is quite specific about what happened to a missing ID. The client could finish gathering the system information and send the request. On the platforms the check applied to, the server treated the missing ID as invalid and returned an empty catalogue. This is in 2002. [Microsoft](https://news.microsoft.com/source/2005/07/25/windows-genuine-advantage-1-0-goes-live/) piloted Windows Genuine Advantage in September 2004 and made its validation a requirement for Windows Update in July 2005. Security updates remained available without validation through Automatic Updates and the Download Center.

```cpp
Status = NtLicenseRequestA( "SMBServer", szVersion, &( pClient->m_hLicense), &NtLSData);
```

```text
CAPTION "License Violation"
FONT 8, "MS Shell Dlg"
BEGIN
    LTEXT           "You have requested a change that violates the license agreement.  The license for this product only allows for a one-time change from a Per Server to a Per Seat configuration.",
                    401, 30, 6, 207, 29
    LTEXT           "Do you want to cancel this request?", 402, 30, 41, 207,
                    8
    DEFPUSHBUTTON   "&Yes", IDCANCEL, 45, 57, 40, 14
    PUSHBUTTON      "&No", IDOK, 101, 57, 40, 14
```

```c
//
// Loop forever waiting to be given the opportunity to serve the
// greater good.
//
for ( ; ; ) {
   //
   // Wait to be notified that there is work to be done
   //
   Status = NtWaitForSingleObject( ReplicationEvent, TRUE, NULL );
```

A few lines further down, before it sends anything, “So they said, go replicate my son… Yeah, but first we must ask the master for permission.” The same code was compiled into Not For Resale editions with the count fixed at three or five connections for BackOffice kits, ten for a special NT Server. The applet holds the NFR edition of Small Business Server to two users. The 1996 readme has this just after the list. “Marketing forces being what they are, I'm sure more versions will appear.”

Terminal Services counted its users in License Logging as `TermService`, but its licences came from a separate server. The messages call it the Hydra License Server, from Terminal Server’s old code name. Until it had been activated with Microsoft over the Internet, by web page or by telephone it could only issue temporary licences. Each licensing mode got a small policy class. There was Per Seat, Per Session (formerly Concurrent), Remote Desktop for Administration with its two connections, and XP’s single-user Remote Desktop. XP’s whole policy takes 63 lines and introduces itself as “A dummy licensing policy for Personal TS.” A small table in the module answers a different question, whether the client already has a licence included. The rows are other, Windows 2000, XP and later clients. In the Windows 2000 server column the other-client row is denied and the next three are allowed, which is where the entitlement for Windows 2000 and XP Professional clients comes from. The next two columns, XP-generation and later servers, deny a built-in licence to all four.

```cpp
#define DENY_BUILTIN                    0
#define ALLOW_BUILTIN                   1

static char LicenseTable[NUMBER_OF_CLIENT_OS][NUMBER_OF_TERMSRV_OS] =
{
        {DENY_BUILTIN,  DENY_BUILTIN, DENY_BUILTIN },
        {ALLOW_BUILTIN, DENY_BUILTIN, DENY_BUILTIN },
        {ALLOW_BUILTIN, DENY_BUILTIN, DENY_BUILTIN },
        {ALLOW_BUILTIN, DENY_BUILTIN, DENY_BUILTIN }
};
```

To find its licence server, the terminal server tried the administrator’s list, then servers published in Active Directory, then the local domain or workgroup. The comment in `efind.cpp` is “TODO: add error codes/handling to all of this”. In Active Directory the code tries its site first. If that fails, it asks the other sites using a separate search filter.

```cpp
#define LICENSE_SETTINGS                L"TS-Enterprise-License-Server"
#define LICENSE_SETTINGS_FORMAT         L"LDAP://CN=%ws,CN=%ws,CN=%ws,%ws"
#define LICENSE_SETTINGS_SIZE           CWSTR_SIZE(LICENSE_SETTINGS)
#define LICENSE_SETTINGS_FORMAT_SIZE    CWSTR_SIZE(LICENSE_SETTINGS_FORMAT)
#define SITES               L"sites"
#define SITES_SIZE          CWSTR_SIZE(SITES)
#define CONFIG_CNTNR        L"ConfigurationNamingContext"
#define CONFIG_CNTNR_FORMAT L"LDAP://CN=%ws,%ws"
#define CONFIG_CNTNR_FORMAT_SIZE    CWSTR_SIZE(CONFIG_CNTNR_FORMAT)
#define ROOT_DSE_PATH       L"LDAP://RootDSE"
#define ADS_PATH            L"ADsPath"
#define SEARCH_FILTER       L"(CN=TS-Enterprise-LicenseServer)"
```

Setup creates the object as `TS-Enterprise-License-Server`. The search of the other sites runs License and Server together, and I couldn’t find that spelling anywhere else in the tree. As far as I can tell, that search would miss the object. I haven’t been able to test it.

## Odds and ends

- Many of the drivers that came with XP show 7/1/2001 and version 5.1.2535.0 in Device Manager, although XP was build 2600 and was finished in August. Both of those numbers are written down in tools/razzle.cmd.tools/razzle.cmd, lines 194 to 196`@rem Set the default inf stamp date for WinXp. set STAMPINF_DATE=07/01/2001 set STAMPINF_VERSION=5.1.2535.0`Unless a component asks for a different date or version, those are the values the build stamps into its INF file.
- Notepad decides whether a file without a byte-order mark is Unicode by asking IsTextUnicode. “If it doesn't, bug IsTextUnicode”, says the caller about the possibility of it getting the answer wrong. The heuristic compares how much the high and low bytes of each 16-bit unit vary. An ordinary English sentence can look like 16-bit text to that test. In the well-known four-word example the text comes back as 畂桳栠摩琠敨映捡獴.
- Bliss, often called the most viewed photograph ever, is in the tree as a 51 KB JPEG. Setup converts it to a 1.4 MB BMP “since user can't handle .jpg's and we don't want to force Active Desktop on”.
- XP’s graphical setup kept a couple of the developers’ debugging hooks in the shipping build. One carried the note “Can be turned off before we ship if we don't find use for this”. It stayed on, which is why setup pauses for two seconds before getting under way.
- When the Pentium division bug turned up in 1994, NT gained a boot test that divided 4195835 by 3145727, multiplied the result by 3145727 again and checked that 4195835 came back.base/ntos/ke/i386/kernlini.c, lines 2234 to 2243`Dividend = 4195835.0; Divisor = 3145727.0; _asm { fld Dividend fdiv Divisor ; test known faulty divison fmul Divisor ; Multiple quotient by divisor fcomp Dividend ; Compare product and dividend fstsw ax ; Move float conditions to ax sahf ; move to eflags`On a flawed chip NT could switch off the floating-point unit and handle those instructions in software in `ntdll`. The emulator’s files say “by Tim Paterson”. The Tim Paterson who wrote 86-DOS was back at Microsoft then, so I think it’s very likely him. In XP nothing sets the variable that runs the test. The code was still in the tree.
- IE6 decides between its quirks and standards modes in one function. The Windows 2000 help files get special consideration because, as the comment points out, “Windows 2000 is already shipped”. One old doctype is a “Netscrape bookmark file”. In wininet you can also find HttpOnly, a cookie flag familiar from much later web applications. It debuted in IE6 SP1 in about a dozen lines of code.
- There's an email thread in the font subsetter, windows/core/ntgdi/fondrv, complete with instructions to “Read this email thread in reverse order”. The subject in April 1996 was “Middle Dot”. Why should byte 0xB7 in the Windows character set show a bullet? In 1992 Word had been using the glyph to mark the spaces when you showed the formatting. The true middle dot ran into the letters next to it at small sizes. Apparently the decision still needed explaining four years later.
- XP's first firewall put the log format on a separate line. The header of every log began “#Verson: 1.0”.
- How does Explorer go from the list of files you're copying to a number of minutes left? In `shell/shell32/copy.c` a file counts for one point, a folder for one, and 32 KiB of data for another. Move within a drive and no points go on copying the data. Move to another drive and each file and folder counts twice since the old one has to be deleted after the new one is made. Every two seconds the dialog counts how many points it got through. To estimate the rate for the rest it gives that new speed one vote and the previous speed two, then divides the points left by the resulting average. It takes a while for news of a slow disk to get through to the dialog.shell/shell32/copy.c, lines 3101 to 3112`else if (dwTimeLeft > 60) { // Note that dwTime is at least 2, so we only need a plural form LoadString(HINST_THISDLL, IDS_TIMEEST_MINUTES, szFmt, ARRAYSIZE(szFmt)); dwTime = (dwTimeLeft / 60) + 1; } else { LoadString(HINST_THISDLL, IDS_TIMEEST_SECONDS, szFmt, ARRAYSIZE(szFmt)); // Round up to 5 seconds so it doesn't look so random dwTime = ((dwTimeLeft+4) / 5) * 5; }`The final adjustment is for the person sitting there watching. Seconds go up to the nearest five “so it doesn't look so random”. Over sixty seconds it's rounded up to minutes, over four hours the dialog stops offering a figure. A comment says it updates every ten seconds. The actual timer says 2,000 milliseconds. Raymond Chen [wrote in 2004](https://devblogs.microsoft.com/oldnewthing/20040106-00/?p=41193) that you can know the amount of work left perfectly well and still have to guess what the disk or the network will do next.

## What was cleaned out of the comments

We have something better than an impression that the comments were tidied up. Kuro5hin quoted the Windows 2000 originals in 2004 in [“We Are Morons: a quick look at the Win2k source”](http://web.archive.org/web/20040401115821/http://www.kuro5hin.org:80/story/2004/2/15/71552/7795), counting “a dozen or so” f-words and s-words. Take XP SP1's C, C++, assembly and header files and search for the f-word. Zero. Take some of the surrounding words from the Kuro5hin piece and they're still here. There's a particularly obliging pair in `shell32`'s `util.cpp`.

> the fucking alpha cpp compiler seems to fuck up the goddam type "LPITEMIDLIST", so to work around the fucking peice of shit compiler we pass the last param as an void *instead of a LPITEMIDLIST

> “alpha cpp compiler confused by the type "LPITEMIDLIST", so to work around this we pass the last param as an void *instead of a LPITEMIDLIST”.

```c
/*
 *      !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
 *      !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
 *      !!!!!!!IF YOU CHANGE TABS TO SPACES, YOU WILL BE KILLED!!!!!!!
 *      !!!!!!!!!!!!!!DOING SO MESSES UP THE BUILD PROCESS!!!!!!!!!!!!
 *      !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
 *      !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
 */
```

Was it PoliCheck? Microsoft had such a tool, and Michael Kaplan [wrote about it](http://archives.miloush.net/michkap/archive/2010/12/04/10100294.html) in 2010, but that doesn't tell us what ran on these files. Common controls still get “stinking piece of shit”, Notepad gets “such a #@@!@#@ an app”, and Calculator gets as far as explaining “what the [censored] I did here”. Leave the speech dictionaries aside and there are two traces of the f-word elsewhere. One's a label in a prebuilt DLL from the 16-bit compiler tools, cut off after 31 characters at `JMPLOADZEROBECAUSETHISFUCKINGLA`. In its source the same label now reads `JMPLoadZeroBecauseThisLanguageHasNoFarConditionalJump`. The other is on line 1252 of `junkmail.lko`, in the 1998 spam filter. For everything that went into getting that word out of the tree, the email model only gave it a weight of 0.028.

As for “we are such morons”, the developers were talking amongst themselves. What went to the public SDK depended on hsplit, rewritten in 1996, which split a `.w` file into public and private headers. The complaint about a wizard redesign between IE4 and IE5 is in the private part of `shell/published/inc/prsht.w`. There were two unrelated wizard styles with similar names to accommodate. What people outside Microsoft saw of the discussion was one flag, `PSH_WIZARD97`.

```c
#if (_WIN32_IE >= 0x0400)
//----- New flags for wizard97 -----------
;begin_internal
// we are such morons.  Wiz97 underwent a redesign between IE4 and IE5
// so we have to treat them as two unrelated wizard styles that happen to
// have frighteningly similar names.
#define PSH_WIZARD97IE4         0x00002000
#define PSH_WIZARD97IE5         0x01000000
;end_internal
#if (_WIN32_IE < 0x0500)
#define PSH_WIZARD97            0x00002000
#else
#define PSH_WIZARD97            0x01000000
#endif
```

An exemption from checking a FAT volume gets explained as “a reasonable hack-o-rama to make BillG happy”. Gates had installed Beta 3 and got chkdsk on his machine. Setup wrote to the disk late in the installation. By the time of the check, other activity on the volume had left it temporarily looking dirty. The last sentence identifies the bigger trouble. FAT didn't have a journal.

```c
//  This logic is a reasonable hack-o-rama to make BillG happy
//  since his machine ran chkdsk after he installed Beta 3.  Why?
//  'cause setup cracked a non-exclusive DASD handle near the
//  end of setup, wrote some data, closed the handle and we
//  set the verify bit ... came back around and saw that other
//  arbitrary activity had left the volume in a temporarily dirty
//  state.
//
//  Of course, the real problem is that we don't have a journal.
```

Now read the FAT driver Microsoft published as an [open sample on GitHub](https://github.com/microsoft/Windows-driver-samples/blob/b8d3abcd822aafc27af851f7ec6b8938b21e57b5/filesys/fastfat/verfysup.c#L1242-L1250). “This logic is a reasonable change. Why?” Everything from the explanation to the sentence about the journal is still there. Only the account of BillG's machine has slipped out of the story.

## The swearing that survived

You could still swear in print if you spelt things inventively. The file cache, on its way to waking the thread that writes to disk, calls a routine which under a particular condition will do nothing. The programmer had to go and read somebody else's source to find out that much. “I had to peak in the sources”, the comment begins, and “Sheeeeit!” is how it ends.

```c
//  I had to peak in the sources to verify that this routine
//  is a noop if the Flink is not NULL.  Sheeeeit!
```

OLE had a master file defining extension interfaces for headers outside developers were going to use. The house rule at the top of it was “Keep random shit OUT of this subdirectory, or die.”

```text
//  Warning:    Keep random shit OUT of this subdirectory, or die.
```

```cpp
// We seem to have shipped this thing with a giant leak.  The object is supposted to set
// pClientInfo[dwClient].wcsDescription to NULL if the registry value should be used instead
// of the buffer.  However we just allocated a buffer for pClientInfo[dwClient].wcsDescription
// in the code above (this is the dumbass part).  All the filters then set this pointer to
// NULL and it's bye-bye buffer.  I can't simply not allocate this memory because some cleaners
// might rely on being able to use this memory and we shipped it that way.
LPWSTR wszDumbassLeakProtection = pClientInfo[dwClient].wcsDescription;
```

The F1 help fix for the networking tools' IP address controls is described in exactly the same terms in three files, down to the two `“f**king”s` at the beginning and the `“*SIGH*”` at the end. `rundll32` calls `SetErrorMode` to “turn off critical error bullshit”. The failure code for a crash dump, over in Windows Error Reporting, goes into `dwAwShit`. Somebody copying a warning into nine DirectShow files had exercised their editorial discretion. A “<deleted> person” had turned the damned level 4 warnings back on in the header.

## What Microsoft said about itself

Program Manager still built as `progman.exe`. Whoever wrote this bit of its DDE code would have liked to ask a simple question about window state and couldn't. Their professional opinion of the Windows API is that “it really is the worst windowing system I have ever used.” I rather like the consolation they find for a lack of consistency in the design. “Luckily orthogonality doesn't affect stock prices :-)”.

```c
// It would be nice if there was some way to query a SW_ value
// but I guess it would too much to ask for windows to be even remotely
// orthogonal.  I don't know who "designed" the Windows API but it
// really is the worst windowing system I have ever used.
// Luckily orthogonality doesn't affect stock prices :-)
```

The person making FTP folders work in XP thought wininet could have done something about a bug where files looked like directories. The wininet team couldn't reproduce it. “It's no repro because I did this work around!”, says the person who had made the folders work.

```cpp
// NOTE: IE #30208: Currently broken in wininet.  The dorks in wininet never fixed this because
//       they say it's no repro.  It's no repro because I did this work around!$#!@@#%!!!
//
//         I want to test the attribute flags but for some reason the FILE_ATTRIBUTE_DIRECTORY bit
//         is also set for files!!!! (!@(*#!!!)
```

In IIS somebody stopped in the middle of calculating the length of a redirect page to consider what a custom error file might contain. The writer doubted the calculation could handle a useful custom error page. The comment opens “This code is so `@#$#%@%$`.” By the end they're angry enough to suggest a beating for whoever wrote it.

The longest complaint belongs to the IIS FTP server. A fix for idle timeouts had broken shutdown. With three days to go until K2 Beta 1 (IIS 4 in 1997), the author put in a temporary workaround and left “REMOVE THIS POST BETA 1 AND FIX USER_DATA PROPERLY!!!!”. The first line is “Geezsh, I hate my life.” The workaround was still there in 2002. One thing that did get attention, according to a March 1998 note, was a debug message about masking the FTP bug. Someone had sent the checked DLL to Ernst & Young and the message had caused “some embarrasment”.

Microsoft's 16-bit network library read results from the DOS network emulation even when it didn't yet know that the call had worked. “IT DOESN'T LOOK AT THE RETURN CODE FIRST.” The next line attempts to do on paper one of Sam Kinison's screams.

```c
// This function tries to unpack BX entries from the enum buffer as
// soon as control is returned after the call to the redir via DoIntx. BUT
// IT DOESN'T LOOK AT THE RETURN CODE FIRST. As Sam Kinnison used to say
// AAAAAAAAAAAAAAARRRRRGH AAAAAAARGHH AAAAAAARGHHHHHHH!!!!!!!
```

In the DHCP, WINS and IPX consoles, the function for opening property sheets is called `DoPropertiesOurselvesSinceMMCSucks`. Health Monitor also has some advice for the next person who expects MMC to initialise it just once. “But you know those MMC clowns…” I like the solution in the dial-up Connect dialog, which can't identify its drop-down list because Windows didn't give the list a parent. It makes the thing 19,591 pixels wide, then goes looking for a window that wide on the desktop. With Office XP installed, Explorer puts Windows icons on images and on the Word, Excel, Access, PowerPoint and FrontPage web pages. The Office icons were deemed ugly, whereas “ours are so beautiful…office wont mind”. The loop to do it is headed “replace this ugly chicken”.

Some comments are addressed to Microsoft at large. In August 1991 a resource compiler programmer found a way to handle Unicode files for the tool that built Windows' dialog boxes. “I'll be the first person to admit that this is an ugly solution, but hey, we're Microsoft :-)”. The state flags in the window manager's central header double as painting hints and carry an “AWESOME HACK ALERT!!!”. For a measure of its magnitude the comment suggests consulting the national debt.

```c
/*** AWESOME HACK ALERT!!!
 *
 * The low byte of the WF?PRESENT state flags must NOT be the
 * same as the low byte of the WFBORDER and WFCAPTION flags,
 * since these are used as paint hint masks.  The masks are calculated
 * with the MaskWF macro below.
 *
 * The magnitude of this hack compares favorably with that of the national debt.
```

A port in the DirectPlay multiplayer code will be familiar from old firewall guides. In the source the constant is 2234. The code forgot to convert it to network byte order, which made its real port 47624. “We are living with the mistake.”

```c
// Oops! We forgot to convert these constants to net byte order in the code so we
// are really using port 47624 (0xBA08) instead of 2234 (0x08BA)
// We are living with the mistake.
#define SERVER_STREAM_PORT 2234
#define SERVER_DGRAM_PORT 2234
```

Windows Write, the 16-bit word processor from Windows 1.0, still has a directory in the XP tree. Somebody following the build instructions couldn't quite get the WRITE.EXE they'd had in Windows 2.x and went round asking the people who'd been there. Their first finding was “Nobody wants this product or claims responsibility for it.” Everyone who'd worked on it, with it or even around it seems to have found it a nightmare.

```text
The above procedure was not generating quite the same WRITE.EXE as we've
previously had (Win 2.x).  In talking with anyone who's ever been involved
at all, this is the information I have learned:

   1. Nobody wants this product or claims responsibility for it.
   2. It has been a nightmare for everyone who has worked on, with,
      or around it.
```

They also had a file called `EDM.EDM`, on which the readme observes “hey, file naming is our specialty here at MS”.

I also found two comments addressed fairly directly to people who worked there. The listbox code remarks on the UI people being “sillier than your 'typical dumb user'” over a little-known Shift+F8 mode. A debugger extension for the window manager expects a tag by number. Give it the name instead and the error addresses a colleague by his first name and asks “How long have you been here?”

## What Microsoft said about everyone else

```c
// Compaq machines have their own special ways to be busted.  So,
// when dealing with Compaq, never believe their MP table at all.
// Go straight to probing the hardware.
//

if (!strstr(PcMpTablePtr->OemId, "COMPAQ")) {
```

An upgrade has to remove three Intel networking components. Somebody put that job in `HrRemoveEvilIntelWinsockSPs`, and at least gave the next fellow the bug number and an explanation: “a complete hack to cure RAID 332622, but it's all we can do this late in the ship cycle”. Sound Recorder's complaint is about Creative Labs. The card gives the buffer back marked done, then when Windows tries to release it the card says it's still playing. The author had thought Media Vision had the field to itself in this sort of “Creativity”.

```c
//  because Creative Labs thinks they know what they are doing when
//  they don't, we cannot rely on the unprepare succeeding like it
//  should after they have posted the header back to us... they fail
//  the waveInUnprepareHeader with WAVERR_STILLPLAYING (21h) even
//  though the header has been posted back with the WHDR_DONE bit
//  set!!
//
//  absolutely smurphingly brilliant! and i thought Media Vision was
//  the leader in this type of 'Creativity'!! they have competition!
```

```c
// At least one vendor uses the y from LPTx.y to determine the
// location of their device in the 1284.3 daisy chain.  We
// have chastised this vendor for using this undocumented
// interface and they have apologized profusely and promised
// to try to avoid using undocumented interfaces in the future
// (at least without telling us that they are doing so).
```

WordPerfect used to open Control Panel hidden so it could talk to it. In the source it goes by NerdPerfect. The people dealing with this say “we are blowing off fixing the communication stuff”, which is how the Control Panel launcher came to disregard requests to open hidden. Lotus got a review in the themes engine's list of programs to leave alone when drawing title bars. The list is switched off in this build, but you can still read about WordPro, “a particularly poorly implemented app”, and a WordPerfect compatibility menu someone thought was “the elephant man of modern software”.

```cpp
L"WordPro",     // 285065: Lotus WordPro, a particularly poorly implemented app.
L"SmartCtr",    //         It's WordPerfect compat menu is the elephant man of modern software.
```

Or take a piece of padding in the structure Windows 9x kept for a thread. That old kernel code is here for 16-bit programs and the padding has to stay. Somebody at SAS got the internal layout and the statistics package reads something at a particular offset. “Whoever gave this internal structure to SAS is a bonehead. Break SAS and see what happen”. There's a little more invention in the 1992 NT User Manager. It needed accounts while an API was missing, so its fake users include Winnie The Pooh, “Soviet Union - NOT”, and one called “Unix Yuck”. The last one's description is “Unix - why ask why?”

## The rest of the jokes

```text
        ; Invalidate the processor cache so that any stray gamma
        ; rays (I'm serious) that may have flipped cache bits
        ; while in S1 will be ignored.
        ;
        ; Honestly.  Intel asked for this.  I'm serious.
        ;
;.586
;        invd
```

The HAL has opinions about clocks. A power-management timer has given a reading earlier than the previous one, so “maybe it's time to upgrade that 200MHz CPU if you want fast boot!” A second complaint is spelled “We already had one decreasing read, looser!” Look up `HalpPCIType2TruelyBogus` if you want the longer treatment. On a multiprocessor machine with the old way of reading PCI configuration space, its fix involves stopping every processor. The description starts “This is a piece of work”, uses “bad” about ten times and still has more to say under “While I'm flaming.” In the register map for the multimedia timer that became HPET, four of the padding fields are called `Unknown`, `Mystery`, `Secret` and `Abyss`.

```cpp
// "I'm sorry, Dave, I can't let you do that."

LWSTDAPI_(void) SHRestrictedMessageBox(HWND hwnd)
```

Why does XP's Registry Editor put “Windows Registry Editor Version 5.00” at the head of a file it exports? Why not REGEDIT5? “Sit back, and I will tell ye a tale of woe.” The Windows 95 reader got as far as the character after REGEDIT. A 4 indicated the Windows 95 format. Anything else, which would have included a 5, went to the Windows 3.1 reader. The newer source actually quotes the offending line and observes, “Of course there won't be a version 5 of regedit. Version 4 was perfect!”

Programs that WMI's command-line event consumer launched were allowed only so much time to finish. The method that arranges for one to be terminated is called ScheduleAssassination. It takes the program's process handle as hVictim and the appointed time as lastMeal.

```cpp
// hVictim is a handle to a process
// last meal is the scheduled execution date
HRESULT CProcKillerTimer::ScheduleAssassination(HANDLE hVictim, FILETIME lastMeal)
```

Three sample events turn up in a debug WMI event viewer. The “Coffee machine” reported “Device off”. “Human Chicken” reported “Low Caffiene” because it “Can't operate coffee machine before drinking coffee”. Severity one was reserved for 12:30 on 14 January 1998 and the server was “Reality”. Event: “End of World”. Explanation: “The big guy is mad about everything”.

```cpp
data->m_severity = 1;
data->m_time = COleDateTime(1998, 1, 14, 12, 30, 0);
data->m_EClass = _T("End of World");
data->m_server = _T("Reality");
data->m_desc = _T("The big guy is mad about everything");
```

```c
/*
 *  WIN_CFGPRESENT is used to indicate that the Citrix configuration
 *  information is present in the User Parameters section of the user's
 *  SAM record.
 */
#define WIN_CFGPRESENT L"CfgPresent"
#define CFGPRESENT_VALUE 0xB00B1E55
```

`Oh_Freddled_Gruntbuggly` does nothing. An IIS library on Alpha needed one function in it, so somebody obliged with the opening of the Vogon poem from The Hitchhiker's Guide to the Galaxy, in `hitchhiker.cpp`. An Active Directory cache page can be `bfdfClean`, `bfdfUntidy`, `bfdfDirty` or `bfdfFilthy`. “Banana” is the resource name of Task Manager's process context menu. DirectPlay could send a debugging message to stop a peer in its debugger. The log on one side says “sending DIE PIGGY. sayonara sucker”, on the other “THIS IS ONE DEAD PIGGY”. I've left out a name and extension. The sender is disabled in this build.

One performance-counter DLL loses the train of thought halfway through a sentence: “First we have to a DestroyObject on all the objects that this process has created, this we do by - interrupt - missed what I was thinking !!!!”. The person hard-coding 1999 into a release script that expanded two-digit years reckoned they'd be dead in 2099, “sue me then.” Sound Recorder marks its writer's first goto in ten years, followed thirty-five lines later by the second. The 16-bit video code draws a frame the AVI player has told it to skip to compensate for a player bug. “Works fine in theory, but in theory, communism works!” In the kernel's user-mode security editor the unfinished privileges tab tells the user, “I'm sorry, but due to the lack of time and interest, individual privilege selection is not yet supported.” The ACPI bus driver describes talking to the power and plug-and-play firmware as “black magic”. After reading some of it I'd call that fair.

Microsoft, Microsoft, Microsoft, Microsoft, Microsoft, Microsoft, Microsoft. Those are the seven forbidden words in the OEM Preinstallation Kit's check on the support text a PC maker could supply. The first is a literal string and the remaining six are variables that resolve to the same thing. “Now make sure they don't use any naughty words”, says the loop.

```text
[IllegalWords]
Microsoft
%msft_loc1%
%msft_loc2%
%msft_loc3%
%msft_loc4%
%msft_loc5%
%msft_loc6%
```

## Where the source lived

[Raymond Chen dates the move](https://devblogs.microsoft.com/oldnewthing/20180122-00/?p=97855) from SLM to Source Depot to “shortly after Windows 2000 shipped”, which as far as I can tell makes XP the first Windows developed on it. SLM, the Source Library Manager, was pronounced “slime”. The clients cooperated to maintain one central copy and there were no branches. Source Depot was “an authorized fork of Perforce”. Three genuine `slm.ini` files went with a printer driver by accident. They still refer to `//EIGOS100/SLM` and a directory under the old `NT/PRIVATE` tree. A fourth, under `enduser/speech/ce/public`, was made expressly to fool an old tool called inallprj. It says quite plainly you are not enlisted in an SLM project.

```text
****************************************************
* This file is for faking "inallprj" to work under *
* a Source Depot client -- you are *NOT* enlisted  *
* in a SLM project here!!!                         *
****************************************************
```

```perl
%depot_list = (("Admin" => "admindepot.sys-ntgroup.ntdev.microsoft.com:2002"),
               ("Base" =>        "basedepot.sys-ntgroup.ntdev.microsoft.com:2003"),
               ("COM" =>         "comdepot.sys-ntgroup.ntdev.microsoft.com:2004"),
               ("Drivers" =>     "driversdepot.sys-ntgroup.ntdev.microsoft.com:2005"),
               ("DS" =>          "dsdepot.sys-ntgroup.ntdev.microsoft.com:2006"),
               ("EndUser" =>     "enduserdepot.sys-ntgroup.ntdev.microsoft.com:2007"),
               ("InetCore" =>    "inetcoredepot.sys-ntgroup.ntdev.microsoft.com:2008"),
               ("InetSrv" =>     "inetsrvdepot.sys-ntgroup.ntdev.microsoft.com:2009"),
               ("MultiMedia" =>  "multimediadepot.sys-ntgroup.ntdev.microsoft.com:2010"),
               ("Net" =>         "netdepot.sys-ntgroup.ntdev.microsoft.com:2011"),
               ("PrintScan" =>   "printscandepot.sys-ntgroup.ntdev.microsoft.com:2012"),
               ("Root" =>        "rootdepot.sys-ntgroup.ntdev.microsoft.com:2001"),
               ("SdkTools" =>    "sdktoolsdepot.sys-ntgroup.ntdev.microsoft.com:2013"),
               ("Shell" =>       "shelldepot.sys-ntgroup.ntdev.microsoft.com:2014"),
               ("TermSrv"  =>    "termsrvdepot.sys-ntgroup.ntdev.microsoft.com:2015"),
               ("Windows" =>     "windowsdepot.sys-ntgroup.ntdev.microsoft.com:2016"));
```

The developer dealt with SDX 1.03, in `tools/sdx.pl`. Point `SDXROOT` at an enlistment, select the product, branch and projects wanted (there was an option for all projects), and `sdx sync`, submit or integrate did its work in every project one after another. In 2001 there were scripts both to catch a project pointing to a different branch from the enlistment root, `checkdepots.pl`, and to switch an entire enlistment, `changelab.pl`.

Public was the place to go for another project's headers and libraries. The primary build machine for the branch checked them in. Add or remove a file and you had to put your mail name and reason in `tools/publicchanges.txt`. It says “KEEP THIS FILE SORTED…” twice. The file and its archive record 2,250 entries by 242 people, from “Mistake” and “Fix `public` screwup” to “use in conjunction with sputilsa.lib (temporary)”. Six build files require you to consult a named individual. “Any changes made without doing so will be summarily deleted”.

=tools/buildmachines.txt= lists the labs actually building Windows. `Lab01_N` through `Lab07_N`, with no Lab05, and `Lab10_N`. `changelab.pl` would accept names as far as `lab15_n`. There was `main`, `xpclient` for the product, `xpsp1` for the service pack and a QFE branch for hotfixes. VBL is what the scripts call a lab's build machines, presumably virtual build lab. All told the file contains 158 entries for 146 official machines across fourteen branches. Take the rule about primary machines at the head of the file and then look at the very first branch it lists.

```text
; This file lists the official build machines for each branch.  It's layout
; s/b obvious (machinename,primary/secondary,branchname,arch,chk/fre,notifydl).  There can only be
; one primary build machine for any branch (that's the machine that will be
; checking in most of the published headers and libs).

WINSEXPFI,primary,xpclnt_qfe,ia64,fre,qfebld
WINSEXPFX,primary,XPCLNT_QFE,x86,fre,qfebld
WINSEXPCI,primary,XPCLNT_QFE,ia64,chk,qfebld
WINSEXPCX,primary,XPCLNT_QFE,x86,chk,qfebld
```

One primary per branch is permitted. The first branch, QFE, has four, one for each combination of architecture and flavour. Fre means retail or free and `chk` means debug or checked. Main, `xpclient`, `idx01` and `idx02` also have four. 77 entries say `distbuild`, where several machines shared a build. The 158 entries break down as 82 x86, 72 Itanium, two AMD64 (one machine, two flavours of Cutler's port), and two `axp64`, lab machines for the old 64-bit Alpha.

Read an RI in the comments to `tools/sdx.pm` and you can time an actual delivery. RI is reverse integration, lab up into `main`, whereas ordinary integration went back down to the lab. For build 2268 on 8 September 2000 Lab07 sent a change into each of seven depots. The entries start at five in the afternoon and cover a little over two minutes.

```text
               build  contrib
build type op  branch branch  project    change/timestamp
----- ---- --- ------ ------- ---------- -------------------------
2268  MAIN RI  main   lab07_n admin      15654 2000/09/08:17:00:04
2268  MAIN RI  main   lab07_n base       10928 2000/09/08:17:00:21
2268  MAIN RI  main   lab07_n com        1755 2000/09/08:17:00:29
```

In 2017 Windows finally moved from Source Depot to Git. It had grown to [3.5 million files, 300 GB](https://devblogs.microsoft.com/bharry/the-largest-git-repo-on-the-planet/), 4,000 engineers and 440 branches, with 1,760 lab builds in a day.

## How it was built

How did they get one Windows out every day when developing Windows 2000 had taken about 1,400 developers and 1,700 testers? Mark Lucovsky, one of the original NT engineers, [gave a talk in August 2000](https://www.usenix.org/legacy/events/usenix-win2000/invitedtalks/lucovsky_html/) and described what they had been doing. You needed written permission to change the source. The build lab approved about a hundred changes a day and typed the sync and build commands in itself. In his words, “a developer that mistypes a build instruction can stop the build lab, which in turn stops over 5,000 people”. The lab branches let each lab run its builds, “100% hands off”. Ten in the morning and ten at night each got a “full synch and full build”, with failures detected and mailed to the team. Under `tools` you can read how much of what we now do in CI they had got working.

The first thing you needed was a `build` window. `tools/razzle.cmd`, named after NT's old code name Razzle [according to Chen](https://devblogs.microsoft.com/oldnewthing/20181224-00/?p=100545), gave you “a pure system path”, because “16-bit tools sometimes puke on long paths”. The compilers from the tree went first. It picked the processor and, unless you asked otherwise, gave you a checked build with `DBG=1` and the assertions intact. About 8,500 C files and headers have conditional DBG blocks. Then the command to build Windows was build. Its 20,335 lines are in `sdktools/build` and its history starts on 16 May 1989. It walked `dirs` files to find the directories and `sources` files to find out what one binary needed. There are 3,650 of the former and 13,139 of the latter. Minesweeper's sources, for example, identifies a program named winmine, lists its C files and asks for the Unicode definitions and the C runtime.

```text
TARGETNAME=winmine
TARGETPATH=obj
TARGETTYPE=PROGRAM

INCLUDES=.;..

C_DEFINES=-DWIN32 -D_UNICODE -DUNICODE

USE_MSVCRT=1

MSC_WARNING_LEVEL=/W3 /WX

SOURCES=winmine.c       \
        grafix.c        \
        pref.c          \
        rtns.c          \
        sound.c         \
        util.c          \
        res.rc
```

Look at the makefile beside almost any one of those `sources` files and there's only one line of consequence. All the machinery is in `tools/makefile.def`, 4,532 lines of nmake shared across the tree. Some 7,125 little makefiles say they're for “all the components of NT OS/2”, as the project was called until 1990. `build.exe` sent nmake round three times, to generate files such as the MIDL interfaces and message tables, to compile, and to link. `binplace` then split out the debug symbols and put the binaries where `placefil.txt` told it to (19,593 entries). If a build had no errors, `build.exe` deleted the empty `build.err`. Everything else could watch for the existence of that one file. And an individual developer didn't have to build Windows just to try a change. `PopulateFromVBL.pl` gave you the lab's latest binaries to use with the project you'd compiled yourself.

There is a per-processor makefile too. All the architectures use `/WX` to turn a compiler warning into an error. Two undocumented options caught my eye in the x86 makefile. Its comments translate them: /QIf asks for frame pointer omission records for every function, and /QIfdiv- tells the compiler not to generate a test for faulty Pentiums.

```text
# Undocumented switch definitions
# /QIfdiv- : Don't emit code to test for bad pentiums
# /QIf     : Emit FPO records for every function

ERATTA_FLAGS=/QIfdiv- /QIf
```

An official binary carries the branch name. Somebody using a shared Terminal Services machine for a buddy build gets the branch and computer name, and an ordinary developer gets the branch and their user name. That's how you can look at the 112 stamped tools in `tools/x86` and find that 91 came from somebody's machine or a shared one. One is a header tool for WOW64, which lets 32-bit software run on 64-bit Windows. It was built under Dave Cutler's user name, starting at 20:36 on New Year's Day 2001.

Now follow a build in the lab. `tools/timebuild.pl` has most of the work written out in its running order, a condition on the left, the command it governs beside it.

```perl
    '!NOSYNC         revert_public.cmd',
    '=CHECKSYNC      CHECKWARN      perl %sdxroot%\Tools\sendbuildstats.pl -warn -m revert_public failed',
    '=NOSCORCH       @echo SKIPPING scorch',
    '!NOSCORCH       nmake -lf makefil0 scorch_source',
    '!NOSCORCH       CHECKWARN      perl %sdxroot%\Tools\sendbuildstats.pl -warn -m scorch failed see %sdxroot%\build.scorch',
    '!NOSYNC         sdx sync ...<<timestamp>> -q -h > build.changes 2>&1',
    '=CHECKSYNC      CHECKWARN      perl %sdxroot%\Tools\sendbuildstats.pl -warn -m sdx sync failed',
    '!NOSYNC         sdx resolve -af',
    '=CHECKSYNC      CHECKWARN      perl %sdxroot%\Tools\sendbuildstats.pl -warn -m sdx resolve failed',
    '!NOSYNC         perl %sdxroot%\Tools\ChangesToFiles.pl build.changes > build.changedfiles 2>&1',
    '!NOSYNC         @echo BUILDDATE=<<BUILDDATE_timestamp>> > __blddate__',

#   '                sdx delta > build.baseline',

    '!NOCLEANBUILD   build -cZP',
    '=NOCLEANBUILD   @echo NOT BUILDING CLEAN',
    '=NOCLEANBUILD   build -ZP',
    '                CHECKBUILDERRORS',
    '                CHECKFATAL      perl %sdxroot%\Tools\sendbuildstats.pl -too -buildfailure',
```

Read `!NOSYNC` as unless you've asked to skip the sync, `CHECKWARN` as mail somebody if the previous step failed, `CHECKFATAL` as stop. The first casualties of a clean build were local modifications to the published headers and writable files that Source Depot hadn't supplied, removed by `scorch_source`. The sixteen depots were all synced to the same minute. That date went in the build. The script ran the clean build and if it failed, mailed the people who might have broken it.

=2415.x86fre.main.001222-1745= was an example in the usage text. If build 2415 was to be a retail x86 build from main at 17:45 on 22 December 2000, timebuild could wait for that minute, sync every depot to it, then use it for the name. That's how you read `5.1.2600.1106 (xpsp1.020828-1920)` on an SP1 machine: xpsp1 on 28 August 2002 at 19:20. The number in `ntverp.h` itself was “only modified by the official builder”. You can still read `newver.pl`, a “failed attempt at a auto-newver script, keeping for future reference”. Larry Osterman [traces the round release number to Brian Valentine](https://learn.microsoft.com/en-us/archive/blogs/larryosterman/thinking-about-windows-build-numbers). NT used to advance one a day, but over on Exchange where Valentine came from they rounded up at a milestone. XP got 2600.

It's one thing to notice that a file no longer compiles. Is its last editor the person to drag out of bed? `sendbuildstats.pl` took the broken paths, turned them into directories and asked what files in those directories had been synced since the last build. That gave it a set of changes and a set of people.

```perl
for (<FD>) {
   my($project, $change, $dev, $date, $time, $sdpath, $type) = split;

   next unless $type;

   $_ = $sdpath;

   s|#.*||;               # strip #change
   s|//depot/[^/]*/||i;   # strip //depot/lab
   tr|/|\\|;              # / -> \

   $canonpath = CanonicalizeBuildPath $_;
   next unless $BuildFailure{$canonpath};

   print "Suspect $dev because of change $change affecting $canonpath\n"  if $Verbose and not $Pinged{$change};
   $Pinged{$change}++;

   $Checklist{$dev}++;
}
```

```bat
REM Sleep 15 minutes
sleep 900

REM See if there's a build.err.  If not, retry.
if "%_BuildBranch%" == "Lab01_N" goto Lab01_SpecialWork

:CheckForBuildErrors
if NOT exist %_ntbindir%\build.err goto top
for %%a in (%_ntbindir%\build.err) do if %%~za EQU 0 goto top

REM Is there a build.fixed-err?  If not, page 'em.
if NOT exist %_ntbindir%\build.fixed-err goto PageBuildBreak

REM Are the build break fixed?  If not, page 'em.
set ERRORS=1
for /f "delims=" %%i in ('fc %_ntbindir%\build.err %_ntbindir%\build.fixed-err') do (
    if "%%i" == "FC: no differences encountered" set ERRORS=0
)

if "%ERRORS%" == "0" goto top
```

Eight hours for a complete Windows 2000 build on four processors, according to Lucovsky. Build Console 1.0 in `sdktools/mtscript` could spread the wait around. Its JScript service registered with remote COM. A web page could direct machines the code calls slaves. Main's x86 retail build had four distbuild machines feeding one postbuild host, Lab07's checked Itanium build had ten. A worker cleared the tree, synced on six threads, built and copied its output to the postbuild host. Then it waited for `nextpass`. In a sample for one depot on one machine, 13 April 2000, generating files took about six minutes, waiting for the others 48 minutes, and compiling 27 seconds. Another three hours and fourteen minutes including waits before linking was reported done. `bcbuild.js` knows what to tell a developer trying to publish files while the manager is busy. “Your Laptop is destoryed”.

All that compiling gives you a directory full of binaries and somebody still has to turn it into CDs. `postbuild.cmd` reads a file called `pbuild.dat`. `BEGIN` starts a script that can run alongside the others and `END` waits for one to finish. To find the dependencies you read the comments. One says the catalog signer is waiting on the rule scripts, and the CD image maker waits on compression, which in turn waits on the catalog signer.

```text
BEGIN %RazzleToolPath%\PostBuildScripts\symbolcd.cmd

; start 'bldrule' scripts first because catsign is waiting on them
; and cdimage is waiting on startcompress postcomp, which happens
; after catsign

; The 'bldrule' scripts themselves are ordered by the time
; of execution (my best guess)

BEGIN %RazzleToolPath%\PostBuildScripts\admigration.cmd
BEGIN %RazzleToolPath%\PostBuildScripts\adminpak.cmd
BEGIN %RazzleToolPath%\PostBuildScripts\inetsrv.cmd -o CABGEN
BEGIN %RazzleToolPath%\PostBuildScripts\deploytools.cmd
BEGIN %RazzleToolPath%\PostBuildScripts\wmmkdcache.cmd
```

There are 64 scripts in the postbuild. They compress most of the files with LZX (hence all the `.dl_` and `.sy_` names on the XP CD), compile catalogs of the files' hashes and sign them with a Microsoft test root the testers had to install. The real signature was a separate request. Other scripts index the symbols, put file sizes in the layout that Setup reads for its disk estimates, and assemble seven CD images from the same binaries, Home Edition through Datacenter Server. Hard links let them afford seven copies. A beta got its expiry date here, and a Microsoft Research tool obfuscated the activation files on x86. A failed script might leave its window open with “Possible error, sleeping 30 minutes” for whoever was in the lab. At the end postbuild decided it had failed if it could find the string “error:” in one log. Even writing the finish time to disk has a comment. A timestamp ending in 1 or 2 could accidentally turn its last digit into part of a redirection. They made the output descriptor explicit so they'd keep the whole time.

```bat
REM note we have to use the funny syntax for the redirect here because
REM the date time stamp ends in a number -- if that number is one or two,
REM we'd accidentally redirect the wrong way and lose a digit from our string.
REM
echo %SDTimeStamp% 1>%MyCopyDir%\BuildFinishTime.txt 2>nul
```

## How they knew a build worked

Releasing the build was reserved for official machines. `localrel.cmd` looked for 10 GB of free space, moved the tree into a release directory named for the build and made `latest` point at it. `release.cmd` distributed it to the release servers with `remote.exe`. “Remote.exe always return 6, ignore the return value”. In the main lab there was also a boot-test machine for each product. `autoboottest.pl` reformatted its test partition and installed the new Windows unattended. A private option in winnt32 put text and GUI setup under the kernel debugger and setup's program under `ntsd`, so a crash in the middle of installing Windows could be examined there. autoboottest.pl also left a script in the new system's Startup folder. Whether that script ever ran was itself a test.

```bat
REM Don't create a "booted" remote any longer! It's a security hole!
REM call :LogMe "Create a remote for raiseall.pl"
REM start \%BootTestDrive\%\\tools\\remote /S \"cmd.exe\" Booted

REM  If no wait, start raiseall with quality bvt
if not defined Wait (
   REM BUGBUG Wait 27 minutes before we try to raise the build to give release time to complete.
   sleep 1620
   call :LogMe "Raiseall to BVT on all release servers"
```

You needed a logged-on desktop to get as far as Startup. From there the script allowed 27 minutes for the release to finish copying before asking the servers to raise the build to `bvt`. The celebrated build qualities are a small file in the logs and a latest link for each quality. You can read their order in the Perl script, beginning with pre, then bvt, tst, sav, idw, ids and finally idc.

```perl
my %Ordered_Qualities = ( pre => 1,
                          bvt => 2,
                          tst => 3,
                          sav => 4,
                          idw => 5,
                          ids => 6,
                          idc => 7 );
```

The automatic steps stop at `bvt`. The only mention of setting tst in `tools` is in a usage example. A person had to take it farther. The scripts don't expand those abbreviations. Elsewhere BVT is build verification test. IDW, [according to Chen](https://devblogs.microsoft.com/oldnewthing/20181224-00/?p=100545), means Internal Developer Workstation, “builds stable enough to be self-hosted by the development team”. For the rest I'd be guessing. Microsoft's August 2001 [PressPass](https://web.archive.org/web/2001/http://www.microsoft.com:80/presspass/features/2001/aug01/08-24windowsxprtm.asp) account says a daily build went “to the 'Build Verification and Test' Lab for review and identification of new bugs caused by the changes”. That lab had people in it. An SP1 script mails it “Build is ready for BVT”, and `assignbvt.pl`, which could have set tests running by itself, is disabled in every branch's settings. You get another view of the BVT in the source of the products it tested. Passport has an assert commented out with “BVT Break!!!”. IE's window tracing is marked “DISABLED BY DEFAULT (1) for perf reasons (2) to pass BVT on initial checkin”.

You could fail a test well before your change got near a lab. Under `inetsrv/iis/svcs/cmp/checkin` the IIS team's ASP smoke tests print the filename followed by FAIL. Their instructions say “You will need to correct your problem before checking in”. An IIS that wouldn't shut down afterwards failed too. There are developer regression tests, or DRTs, in the shell, COM, WMI, ADSI and network redirector. For IE's HTML engine Trident you went to the Gauntlet, itself an HTML application at `inetcore/mshtml/tools/whistgaunt.hta`. Its wizard took your change, queued it on a server and had it built, tested and checked in on your behalf. Options commented out since suggest it once could have merged several people's changes too. Before getting past the mail page you had to give it four quite human pieces of information: who tested it, who reviewed the code, a summary, and the binaries affected.

```js
case 2:
    fRet = fRet || VerifyValue(mail_tester, 'value', '', 'Tested By');
    fRet = fRet || VerifyValue(mail_codereview, 'value', '', 'Code Reviewer');
    fRet = fRet || VerifyValue(mail_summary, 'value', '', 'Summary');
    fRet = fRet || VerifyValue(mail_binaries, 'value', '', 'Binaries Affected');
    break;
```

On x86 `razzle.cmd` also put PREfast in everybody's path and updated it when a later version had been synced. This is the checker Microsoft later shipped with its compilers as `/analyze`. The other name that comes up is PREfix, the Microsoft Research simulator that looked at a whole program. Its public header supplies macros to tell it when a path is impossible. About 200 lines of comments are concerned with satisfying one checker or the other. [ZDNet reported](https://web.archive.org/web/20070113144123/http://news.zdnet.co.uk/software/0,1000000121,2076967,00.htm) on a Lucovsky memo in February 2000. It said Windows 2000 was going out with “over 63,000 potential known defects” and more than 65,000 potential issues reported by PREfix, and that new code for Whistler, as XP was then called, wouldn't be checked in until they were fixed.

## Who wrote it, and when

How much of this was the work of any particular person? One courtesy the NT team did the reader before anybody had thought of a leak was to put an Author field in each file, usually along with a date. You can read much of the kernel in the order in which it was made.

```c
/*++

Copyright (c) 1989  Microsoft Corporation

Module Name:

    eventobj.c

Abstract:

    This module implements the kernel event objects. Functions are
    provided to initialize, pulse, read, reset, and set event objects.

Author:

    David N. Cutler (davec) 27-Feb-1989
```

Read the dates on Dave Cutler's dispatcher objects. Events on 27 February 1989, semaphores the day after, timers on 2 March. On the 4th he did threads, the 5th APCs, the 6th DPCs and the 7th processes. Gary Kimura, Mark Lucovsky, Lou Perazzoli and Steve Wood have files dated that year too. Eleven years later Cutler is doing the AMD64 kernel, starting with `initkr.c` on 22 April 2000 and on into 2001, on a processor still in simulation. One register has to be written before another “to work around a bug in the simulator”. Forrest Foltz, porting the HAL, gets as far as “The simulator takes about a day to go through this, so for right” and never finishes the thought. And in one place the date is whatever you make of “2-Feby-2000”.

You might expect the first 64-bit Windows to be in the directory for the first 64-bit XP you could buy. Instead look beside `alpha`. The memory manager in `axp64` has an entry by Landy Wang on 2 June 1998, “Modifications for full 3-level 64-bit NT.” Someone took the trouble to draw where the addresses went.

```text
    Virtual Memory Layout on the AXP64 is:

                 +------------------------------------+
0000000000000000 | User mode addresses - 4tb          |
                 |                                    |
000003FFFFFEFFFF |                                    | MM_HIGHEST_USER_ADDRESS
                 +------------------------------------+
000003FFFFFF0000 | 64k No Access Region               | MM_USER_PROBE_ADDRESS
                 +------------------------------------+
```

That is virtual address space for a program, with another terabyte reserved elsewhere in the map for the system cache. The machine could have a great deal less physical RAM. Raymond Chen [recalls](https://devblogs.microsoft.com/oldnewthing/20231205-00/?p=109103) that the initial work on 64-bit Windows, code name Sundown, ran on Alpha because those processors already existed while Intel's Itanium was still a simulator. You can see the distinction in Microsoft's [April 1999 WinHEC demonstration](https://news.microsoft.com/speeches/steve-ballmer-speech-transcript-winhec-99/), first Windows 2000 on a Merced emulator, then a physical four-processor Alpha with seven gigabytes of RAM. A [December 2001 account](https://learn.microsoft.com/en-us/archive/msdn-magazine/2001/december/windows-xp-kernel-improvements-create-a-more-robust-powerful-and-scalable-os) confirms that the internal 64-bit Alpha builds were never released. The shipping XP 64-Bit Edition targeted Itanium. The folder preserves the real hardware platform on which the common Windows codebase first made that transition.

```asm
; History:                                                              ;
;                                                                       ;
;  Tue 06-Feb-1990 01:03:54  -by-  David N. Weise  [davidw]             ;
; I got no clue what the history of this thing is, all I know is        ;
; that I got to fix it fast to prevent selector leak.                   ;
;-----------------------------------------------------------------------;
```

“I got no clue what the history of this thing is, all I know is that I got to fix it fast to prevent selector leak.” The stamp on the fix itself is forty-three minutes later.

| HOUR | WHITMER | WEISE | OTHERS | ALL |
| --- | --- | --- | --- | --- |

The clock can show you a whole succession of people in one function. `HmgLock` is the lock on GDI handles. Patrick Haluptzok wrote it in 1991, Charles Whitmer rewrote it in assembly in August 1992 (“The common case falls straight through”), and Cutler added routines in September. A year later, in September 1993, Michael Abrash “Tuned ASM code”. It would be about a year and a half before he went to id Software to work on Quake. In June 1995 Andrew Goossen “Rewrote for Kernel Mode” as graphics was being moved into the kernel for NT 4.0. That's five names in four years.

## The credits nobody saw

The people who wrote Windows wanted their names on the screen, and in this part of the tree there are at least five credit rolls, all of them hidden or switched off one way or another.

Next to the Beziers screensaver sits a file called `winbez.pts` that the build doesn't use. Every byte in it is inverted, so a search for text finds nothing. Flip the bits back and you get 468 names, sorted by first name, from Aaron Contorer to Zvi Berkovich, with Bill Gates, David Cutler, Helen Custer, Michael Abrash, James 'J' Allard and Jim Allchin somewhere in between (and no Steve Ballmer). The Beziers saver that did ship still has a secret mode in its window setup. Set bit 14 of its Width setting and it draws a spinning, pulsing ball of 1,500 dots instead of curves. The code around the ball still has the scaffolding for turning the dots into letters, a font, an off-screen bitmap for text, a text target for every dot and a picker over a list of strings. The list is empty, and the step that draws a string and sends the dots to it is gone.

```c
if (gczScreen & (1 << 14)) {
    Init(hWnd);
} else {
    ghbrushBack = GetStockObject(BLACK_BRUSH);
    ghpenBez    = CreatePen(PS_SOLID, 0, 0xff);
    ghpenErase  = CreatePen(PS_SOLID, 0, 0);
    SelectObject(ghdc,ghpenBez);
    SelectObject(ghdc,ghbrushBack);

    vInitPalette(ghdc);
    wTimer = SetTimer (hWnd, 1, 1, NULL);
}
```

```cpp
#define BLUE_MOON 153

int
NORMAL_STATE::ChooseJointType( )
{
    switch( jointStyle ) {
        case ELBOWS:
            return ELBOW_JOINT;
        case BALLS:
            return BALL_JOINT;
        case EITHER:
            // draw a teapot once in a blue moon
            if( ss_iRand(1000) == BLUE_MOON )
                return( TEAPOT );
```

Microsoft later banned easter eggs from Windows outright, and Larry Osterman [explained why](https://learn.microsoft.com/en-us/archive/blogs/larryosterman/why-no-easter-eggs) in terms of Trustworthy Computing. You should be able to trust that there is nothing on your computer nobody planned, and hidden code can introduce security bugs. Fair enough. It's still a bit sad, because these rolls are the only lists I know of with all those names in one place, and you need a leak to read them.

## Notes and further reading

The copy I read is only part of the leak. By size, most of the 43 GB torrent was an archive of Microsoft patents, and most of the rest was older leaks (MS-DOS, NT 3.5 and 4, Windows 2000, Windows CE, the original Xbox, the Windows 10 Shared Source Kit and more) and some videos. The new part was one 2.9 GB archive holding two trees, XP SP1 and Windows Server 2003. I only read the XP one, and it isn't complete. Neither tree has Winlogon's source, so the XP that a developer compiled from it [wouldn't install](https://www.bleepingcomputer.com/news/microsoft/windows-xp-and-server-2003-compiled-from-leaked-source-code/) as it stood, while Server 2003, the more complete tree, did install once he put in a Winlogon from a retail copy. There's none of the activation code, as the licensing section says. There’s no Pinball or Spider Solitaire, although `shell/osshell/games/dirs` lists both. The compiler source is missing too, along with a handful of scripts that the build calls. One community guide to building the leak reckons the XP and Server 2003 source together are about 70% of the real thing.

- Raymond Chen's *The Old New Thing* gives the other side of most of the compatibility stories here, and Joel Spolsky's How Microsoft Lost the API War has the SimCity story.
- Kuro5hin's We Are Morons: a quick look at the Win2k source (February 2004) has the comments before they were cleaned.
- Michael Keller's FreeCell FAQ covers the Internet FreeCell Project and game 11982.
- For Arabic typography, see my earlier article, the W3C's Arabic Layout Requirements, Edo Smitshuijzen's The big kashida secret, and Chromium's Intent to Prototype for kashida justification.
- Mehran Sahami, Susan Dumais, David Heckerman and Eric Horvitz wrote A Bayesian Approach to Filtering Junk E-Mail (1998), and Heckerman's memoir *Heckerthoughts* tells what happened to the research behind the Outlook Express filter.
- Mark Lucovsky's Windows: A Software Engineering Odyssey at the 2000 USENIX Windows Systems Symposium explains how the NT build lab worked before and after the lab branches. Microsoft's account covers XP's last weeks.
- Its two TechNet articles cover deploying Windows XP Product Activation, what activation sends and what SP1 changed.