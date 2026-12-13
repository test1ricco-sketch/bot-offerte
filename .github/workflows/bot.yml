import os, re, json, html, time, urllib.request, urllib.parse, urllib.error
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

TOKEN = os.environ["TELEGRAM_TOKEN"]
CHAT = os.environ["TELEGRAM_CHAT_ID"]
DEBUG = os.environ.get("DEBUG") == "1"
TZ = ZoneInfo("Europe/Rome")
STATE_FILE = "state.json"

MIN_SCONTO_EURO = 15
MIN_VOTO = 4.0
MIN_RECENSIONI = 40
MAX_POST_PER_RUN = 6
MAX_CONTROLLI = 40

SELLER_MIN_LIFETIME_PCT = 75
SELLER_MIN_LIFETIME_COUNT = 20
SELLER_MIN_PERIOD_PCT = 70
SELLER_MIN_PERIOD_COUNT = 5

QUERIES_ALTA = [
    "scheda video", "ssd nvme", "processore cpu", "ram ddr4 ddr5", "scheda madre",
    "alimentatore pc", "monitor gaming", "braccio per monitor",
    "mouse gaming", "cuffie gaming", "tastiera meccanica",
]
QUERIES_BASSA = [
    "smartphone", "webcam full hd", "microfono usb", "controller gamepad",
    "console", "auricolari bluetooth", "smartwatch", "router wifi 6",
    "tablet", "powerbank", "hard disk esterno", "sedia gaming", "tappetino mouse gaming",
]
PER_RUN_ALTA = 3
PER_RUN_BASSA = 1

HEADERS = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0 Safari/537.36",
    "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
    "Accept-Language": "it-IT,it;q=0.9",
}

ERRORI = []


def get(url):
    for _ in range(2):
        try:
            req = urllib.request.Request(url, headers=HEADERS)
            with urllib.request.urlopen(req, timeout=25) as r:
                return r.read().decode("utf-8", "ignore")
        except urllib.error.HTTPError as e:
            ERRORI.append("HTTP" + str(e.code))
            time.sleep(2)
        except Exception as e:
            ERRORI.append(type(e).__name__)
            time.sleep(2)
    return ""


def bloccata(h):
    if not h:
        return True
    return ("validateCaptcha" in h or "Digita i caratteri" in h
            or "Enter the characters you see" in h or "api-services-support@amazon" in h)


def tg(method, **params):
    data = urllib.parse.urlencode(params).encode()
    try:
        with urllib.request.urlopen("https://api.telegram.org/bot" + TOKEN + "/" + method, data=data, timeout=30) as r:
            return json.loads(r.read().decode())
    except urllib.error.HTTPError as e:
        try:
            return json.loads(e.read().decode())
        except Exception:
            return {"ok": False}
    except Exception:
        return {"ok": False}


def prezzo(s):
    if not s:
        return None
    m = re.search(r"(\d{1,3}(?:\.\d{3})*|\d+),(\d{2})", s)
    if not m:
        return None
    return float(m.group(1).replace(".", "") + "." + m.group(2))


def euro(x):
    return "€" + ("{:,.2f}".format(x)).replace(",", "X").replace(".", ",").replace("X", ".")


def pulisci(s):
    return html.unescape(re.sub(r"\s+", " ", re.sub(r"<[^>]+>", " ", s))).strip()


def parse_ricerca(h):
    out = []
    for chunk in re.split(r'(?=<div[^>]+data-component-type="s-search-result")', h)[1:]:
        m = re.search(r'data-asin="([A-Z0-9]{10})"', chunk)
        if not m:
            continue
        asin = m.group(1)
        t = re.search(r'<h2[^>]*aria-label="([^"]+)"', chunk)
        if t:
            titolo = html.unescape(t.group(1))
        else:
            t = re.search(r"<h2[^>]*>.*?<span[^>]*>(.*?)</span>", chunk, re.S)
            titolo = pulisci(t.group(1)) if t else ""
        im = re.search(r"<img[^>]*s-image[^>]*>", chunk)
        img = ""
        if im:
            s = re.search(r'src="([^"]+)"', im.group(0))
            img = s.group(1) if s else ""
        p = re.search(r'<span class="a-price"[^>]*>\s*<span class="a-offscreen">([^<]+)</span>', chunk)
        o = re.search(r'<span class="a-price a-text-price"[^>]*>\s*<span class="a-offscreen">([^<]+)</span>', chunk)
        v = re.search(r"(\d),(\d) su 5", chunk)
        voto = float(v.group(1) + "." + v.group(2)) if v else 0.0
        rec = 0
        r = re.search(r'aria-label="([\d\.]+) (?:valutazioni|recensioni)', chunk)
        if r:
            rec = int(r.group(1).replace(".", ""))
        else:
            r = re.search(r's-underline-text">\(?([\d\.,]+)( mila| K)?\)?<', chunk)
            if r:
                num = r.group(1)
                if r.group(2):
                    rec = int(float(num.replace(".", "").replace(",", ".")) * 1000)
                else:
                    rec = int(re.sub(r"\D", "", num) or 0)
        out.append({"asin": asin, "titolo": titolo, "img": img,
                    "prezzo": prezzo(p.group(1)) if p else None,
                    "vecchio": prezzo(o.group(1)) if o else None,
                    "voto": voto, "rec": rec})
    return out


def parse_pagina_prodotto(h):
    d = {"prezzo": None, "non_disp": False, "durata": "", "venduto_da": "", "is_amazon": False, "seller_id": None}
    d["non_disp"] = "Attualmente non disponibile" in h or "Currently unavailable" in h
    i = h.find("corePrice")
    blocco_p = h[i:i + 6000] if i >= 0 else ""
    m = re.search(r'class="a-offscreen">([^<]+)<', blocco_p) if blocco_p else None
    if m:
        d["prezzo"] = prezzo(m.group(1))

    mi = re.search(r'id="merchant-info"[^>]*>(.*?)</div>', h, re.S)
    blocco_mi = mi.group(1) if mi else ""
    seller_href = ""
    if mi:
        sh = re.search(r'href="([^"]*seller=[^"]+)"', blocco_mi)
        if sh:
            seller_href = sh.group(1)
    if not blocco_mi:
        tb = re.search(r'tabular-buybox-container.*?Venditore.*?(?:</tr>|</div>\s*</div>)', h, re.S)
        if tb:
            blocco_mi = tb.group(0)
            sh = re.search(r'href="([^"]*seller=[^"]+)"', blocco_mi)
            if sh:
                seller_href = sh.group(1)

    testo_mi = pulisci(blocco_mi)
    d["venduto_da"] = testo_mi
    venduto_match = re.search(r"[Vv]endut[oa]\s+(?:e\s+spedit[oa]\s+)?da[:\s]+([^\.\n]+)", testo_mi)
    nome_venditore = venduto_match.group(1).strip() if venduto_match else testo_mi
    nome_venditore = re.sub(r"\s*[\.\)]\s*$", "", nome_venditore)
    d["venditore_nome"] = nome_venditore or "non indicato"
    d["is_amazon"] = bool(re.search(r"^amazon", nome_venditore, re.I)) if nome_venditore else False

    if not d["is_amazon"]:
        sm = re.search(r"seller=([A-Z0-9]{10,20})", seller_href) if seller_href else None
        if not sm:
            sm = re.search(r"seller=([A-Z0-9]{10,20})", blocco_mi)
        d["seller_id"] = sm.group(1) if sm else None

    dm = re.search(r"(?:Termina tra|Scade tra)\s*([\d:]+)", h)
    if dm:
        d["durata"] = "termina tra " + dm.group(1)
    elif "Offerta Lampo" in h or "offerta a tempo" in h.lower():
        d["durata"] = "offerta a tempo"
    return d


def _estrai_periodo(h, etichette):
    for et in etichette:
        i = h.find(et)
        if i == -1:
            continue
        finestra = h[i:i + 700]
        m_pct = re.search(r"(\d{1,3})\s*%", finestra)
        if not m_pct:
            continue
        pct = int(m_pct.group(1))
        cnt = 0
        m_cnt = re.search(r"([\d\.,]+)\s*valutazion", finestra)
        if m_cnt:
            cnt = int(re.sub(r"[^\d]", "", m_cnt.group(1)) or 0)
        return pct, cnt
    return None, None


def parse_pagina_venditore(h):
    pct30, cnt30 = _estrai_periodo(h, ["Ultimi 30 giorni", "30 giorni"])
    pct90, cnt90 = _estrai_periodo(h, ["Ultimi 90 giorni", "90 giorni"])
    pctvita, cntvita = _estrai_periodo(h, ["A vita", "Lifetime"])
    return {"pct30": pct30, "cnt30": cnt30, "pct90": pct90, "cnt90": cnt90, "pctvita": pctvita, "cntvita": cntvita}


def venditore_affidabile(r):
    if r["pctvita"] is None or r["cntvita"] is None:
        return False, "dati venditore non trovati"
    if r["cntvita"] < SELLER_MIN_LIFETIME_COUNT:
        return False, "poche valutazioni totali (" + str(r["cntvita"]) + ")"
    if r["pctvita"] < SELLER_MIN_LIFETIME_PCT:
        return False, "valutazioni totali basse (" + str(r["pctvita"]) + "%)"
    for etich, pct, cnt in [("30gg", r["pct30"], r["cnt30"]), ("90gg", r["pct90"], r["cnt90"])]:
        if cnt is not None and cnt >= SELLER_MIN_PERIOD_COUNT and pct is not None and pct < SELLER_MIN_PERIOD_PCT:
            return False, etich + " basso (" + str(pct) + "%)"
    return True, "ok"


def carica():
    try:
        with open(STATE_FILE) as f:
            return json.load(f)
    except Exception:
        return {"offerte": {}, "ultimo_recap": ""}


def salva(st):
    with open(STATE_FILE, "w") as f:
        json.dump(st, f, ensure_ascii=False, indent=1)


def didascalia(o):
    pct = round((o["vecchio"] - o["prezzo"]) / o["vecchio"] * 100)
    risp = o["vecchio"] - o["prezzo"]
    t = html.escape(o["titolo"][:110])
    righe = [
        "🔥 <b>-" + str(pct) + "%</b> · " + t,
        "",
        "💶 <s>" + euro(o["vecchio"]) + "</s> → <b>" + euro(o["prezzo"]) + "</b> (risparmi " + euro(risp) + ")",
        "⭐ " + str(o["voto"]).replace(".", ",") + "/5 (" + str(o["rec"]) + " recensioni)",
        "🏪 " + html.escape(o["venditore"] or "venditore non indicato"),
        "⏱ Durata: " + (o["durata"] or "non indicata"),
        "",
        '🔗 <a href="https://www.amazon.it/dp/' + o["asin"] + '">Apri su Amazon</a>',
    ]
    return "\n".join(righe)


def didascalia_finita(o):
    return ("❌ <b>OFFERTA FINITA</b> ❌\n<s>" + html.escape(o["titolo"][:110]) + "</s>\n<s>"
            + euro(o["vecchio"]) + " → " + euro(o["prezzo"]) + "</s>\nNon è più da guardare.")


def invia_offerta(o):
    cap = didascalia(o)
    r = {"ok": False}
    if o.get("img"):
        r = tg("sendPhoto", chat_id=CHAT, photo=o["img"], caption=cap, parse_mode="HTML")
    if not r.get("ok"):
        r = tg("sendMessage", chat_id=CHAT, text=cap, parse_mode="HTML")
        o["tipo"] = "text"
    else:
        o["tipo"] = "photo"
    if r.get("ok"):
        o["msg_id"] = r["result"]["message_id"]
        return True
    return False


def segna_finita(o):
    cap = didascalia_finita(o)
    if o.get("tipo") == "photo":
        r = tg("editMessageCaption", chat_id=CHAT, message_id=o["msg_id"], caption=cap, parse_mode="HTML")
    else:
        r = tg("editMessageText", chat_id=CHAT, message_id=o["msg_id"], text=cap, parse_mode="HTML")
    return r.get("ok")


def main():
    now = datetime.now(TZ)
    st = carica()
    offerte = st["offerte"]
    stat = {"cerca": 0, "carte": 0, "candidate": 0, "inviate": 0, "finite": 0, "bloccate": 0,
            "venditore_sconosciuto": 0, "venditore_scartato": 0}

    attive = [a for a, o in offerte.items() if o["stato"] == "attiva"]
    attive.sort(key=lambda a: offerte[a].get("controllo", ""))
    for asin in attive[:MAX_CONTROLLI]:
        o = offerte[asin]
        h = get("https://www.amazon.it/dp/" + asin)
        o["controllo"] = now.isoformat()
        if bloccata(h):
            stat["bloccate"] += 1
            continue
        pd = parse_pagina_prodotto(h)
        finita = pd["non_disp"] or (pd["prezzo"] is not None and pd["prezzo"] > o["prezzo"] * 1.02)
        if finita:
            if segna_finita(o):
                o["stato"] = "finita"
                o["fine"] = now.isoformat()
                stat["finite"] += 1
        time.sleep(1)

    slot = (now.hour * 60 + now.minute) // 10
    ia = (slot * PER_RUN_ALTA) % len(QUERIES_ALTA)
    ib = slot % len(QUERIES_BASSA)
    scelte = [QUERIES_ALTA[(ia + i) % len(QUERIES_ALTA)] for i in range(PER_RUN_ALTA)]
    scelte += [QUERIES_BASSA[ib]]

    candidate = []
    for q in scelte:
        url = "https://www.amazon.it/s?k=" + urllib.parse.quote_plus(q) + "&rh=p_8%3A10-&s=review-rank"
        h = get(url)
        stat["cerca"] += 1
        if bloccata(h):
            stat["bloccate"] += 1
            continue
        carte = parse_ricerca(h)
        stat["carte"] += len(carte)
        for c in carte:
            if not c["prezzo"] or not c["vecchio"] or c["vecchio"] <= c["prezzo"]:
                continue
            if c["vecchio"] - c["prezzo"] < MIN_SCONTO_EURO:
                continue
            if c["voto"] < MIN_VOTO or c["rec"] < MIN_RECENSIONI:
                continue
            vec = offerte.get(c["asin"])
            if vec and (vec["stato"] == "attiva" or (vec["stato"] == "finita" and vec.get("fine", "") > (now - timedelta(days=3)).isoformat())):
                continue
            candidate.append(c)
        time.sleep(1)
    visti = set()
    uniche = []
    for c in candidate:
        if c["asin"] not in visti:
            visti.add(c["asin"])
            uniche.append(c)
    stat["candidate"] = len(uniche)

    for c in uniche:
        if stat["inviate"] >= MAX_POST_PER_RUN:
            break
        h = get("https://www.amazon.it/dp/" + c["asin"])
        if bloccata(h):
            stat["bloccate"] += 1
            continue
        pd = parse_pagina_prodotto(h)
        if pd["non_disp"]:
            continue

        if pd["is_amazon"]:
            venditore_testo = pd["venditore_nome"]
        else:
            if not pd["seller_id"]:
                stat["venditore_sconosciuto"] += 1
                continue
            hv = get("https://www.amazon.it/gp/aag/main?seller=" + pd["seller_id"] + "&ie=UTF8")
            if bloccata(hv):
                stat["bloccate"] += 1
                continue
            rating = parse_pagina_venditore(hv)
            ok, motivo = venditore_affidabile(rating)
            if not ok:
                stat["venditore_scartato"] += 1
                continue
            venditore_testo = pd["venditore_nome"] + " (" + str(rating["pctvita"]) + "% positive)"

        if pd["prezzo"] and abs(pd["prezzo"] - c["prezzo"]) / c["prezzo"] > 0.02:
            c["prezzo"] = pd["prezzo"]
            if c["vecchio"] - c["prezzo"] < MIN_SCONTO_EURO:
                continue
        c["venditore"] = venditore_testo
        c["durata"] = pd["durata"]
        c["stato"] = "attiva"
        c["data"] = now.strftime("%Y-%m-%d")
        c["controllo"] = now.isoformat()
        if invia_offerta(c):
            offerte[c["asin"]] = c
            stat["inviate"] += 1
        time.sleep(1)

    oggi = now.strftime("%Y-%m-%d")
    if now.hour == 0 and st.get("ultimo_recap") != oggi:
        ieri = (now - timedelta(days=1)).strftime("%Y-%m-%d")
        lista = [o for o in offerte.values() if o.get("data") == ieri]
        if lista:
            righe = ["📋 <b>Recap offerte del " + ieri[8:10] + "/" + ieri[5:7] + "</b>", ""]
            for i, o in enumerate(lista, 1):
                pct = round((o["vecchio"] - o["prezzo"]) / o["vecchio"] * 100)
                riga = str(i) + ". " + html.escape(o["titolo"][:80]) + " — prima " + euro(o["vecchio"]) + ", ora " + euro(o["prezzo"]) + " (-" + str(pct) + "%)"
                if o["stato"] == "finita":
                    riga += " ❌ finita"
                righe.append(riga)
            testo = ""
            for r in righe:
                if len(testo) + len(r) > 3800:
                    tg("sendMessage", chat_id=CHAT, text=testo, parse_mode="HTML", disable_web_page_preview="true")
                    testo = ""
                testo += r + "\n"
            if testo:
                tg("sendMessage", chat_id=CHAT, text=testo, parse_mode="HTML", disable_web_page_preview="true")
        else:
            tg("sendMessage", chat_id=CHAT, text="📋 Nessuna offerta di ieri.")
        st["ultimo_recap"] = oggi

    limite = (now - timedelta(days=10)).strftime("%Y-%m-%d")
    for a in [a for a, o in offerte.items() if o.get("data", "") < limite]:
        del offerte[a]

    salva(st)
    if DEBUG:
        tg("sendMessage", chat_id=CHAT, text="DEBUG: ricerche " + str(stat["cerca"]) + ", prodotti letti " + str(stat["carte"])
           + ", candidati " + str(stat["candidate"]) + ", inviate " + str(stat["inviate"])
           + ", finite " + str(stat["finite"]) + ", pagine bloccate " + str(stat["bloccate"])
           + ", venditore sconosciuto " + str(stat["venditore_sconosciuto"])
           + ", venditore scartato " + str(stat["venditore_scartato"])
           + ". Errori: " + (", ".join(ERRORI) or "nessuno") + ". Ricerche: " + ", ".join(scelte))


main()
