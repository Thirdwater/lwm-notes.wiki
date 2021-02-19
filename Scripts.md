# Script Tag Order

The main client-side scripts are:

1. [`pixiw.js`](https://dcdn.lordswm.com/js/pixiw.js) 3rd-party 2D WebGL renderer
2. [`konvap.js`](https://dcdn.lordswm.com/js/konvap.js) 3rd-party 2D canvas framework
3. [`btypesp.js`](https://dcdn.lordswm.com/js/btypesp.js)
4. [`howler.core.js`](https://dcdn.lordswm.com/js/howler.core.js) 3rd-party audio library
5. [`enginep.js`](https://dcdn.lordswm.com/js/enginep.js)
6. [`usemagicp.js`](https://dcdn.lordswm.com/js/usemagicp.js)
7. [`calccomsp.js`](https://dcdn.lordswm.com/js/calccomsp.js)
8. [`calcpossiblemagic.js`](https://dcdn.lordswm.com/js/calcpossiblemagic.js)
9. [`attackmonster.js`](https://dcdn.lordswm.com/js/attackmonster.js)
10. [`onmousemovep.js`](https://dcdn.lordswm.com/js/onmousemovep.js)
11. [`onmouseupp.js`](https://dcdn.lordswm.com/js/onmouseupp.js)
12. [`show_polep.js`](https://dcdn.lordswm.com/js/show_polep.js)

# Overview

## `btypesp.js`

* Combat types
* Some English/Russian strings (UI texts, spell/talent names)
* 8 player colours

## `enginep.js`

* Animation and rendering related functions
* Mapping mouse position to game coordinates

```javascript
add_obj(name, obj_filename, version, subpath, shadow, callback, not_unit, layer_name, subdir_load)
```

## `usemagicp.js`

* Parse and display magic-related commands

```javascript
/* rn, sor, sf2, frd, chm, ard, dnn, dat, mof, blb, hyp, sed, brk, br2, bld, tor, cld, net, ne2,
 * noa, wnd, msh, bsh, cnf, rgm, dfm, crs, mfs, sld, scd, aci, ltn, dvv, imp, lhd, sel, prs, sph,
 * smb, htc, hrp, inc, ice, psc, psa, rtl, bre, brf, btr, wss, frz, fdc, pss, paa, psf, wrc, wor,
 * fd1, pit, ctb, phm, ent, mar, swm, sts, mtr, cir, mfd, drs, bdd, bda, bdv, lzb, ssh, mga */
usemagic(mag, mc)

/* stg, phr, coc, eod, rsd, rs2, rwl, arm, eqk, fbl, cpt, fw3, st3, fws, css, ini, adp, fw2, snr,
 * snu, fwl, clt, car, def, prp, zat, irr, enr, mfc, blt, ra2, raa, rag, wfr, aas, cbl, flc, tel,
 * rcr, bcr, fmr, woc, ooc, fst, wof, seg, ant, spc, dsp, ds2, bls, kmk, km2, prt, pr2, dtd, mlg,
 * mnl, stb, fls, flw, dwl, blh, spk, bsr, nml, nmc, hfr, mrr, els, tob, bal, dvg, sns, rin, cre,
 * stn, agl, eom, slw */
usemagic2(mag, mc)

/* cha, dsh, rof, rgl, plf, bns */
usemagic3(mag, mc)

/* mvd, spi, lep, lcr, mrl, bom, exp, mm2, csp, mmn, zak, fod, fo2, ben, fbd, cob, dua, aoh */
usemagic4(mag, mc)

/* enc, mnk, slm, hsa, msl, ali, sta, par, opn, inv, ral, at3, at2, ato, stm, chn, spl, eye, sac,
 * swg, ray, sff */
usemagic5(mag, mc)
```

## `calccomsp.js`
## `calcpossiblemagic.js`

Empty file

## `attackmonster.js`
## `onmousemovep.js`
## `onmouseupp.js`
## `show_polep.js`